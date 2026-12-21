---
layout: post
title: "Why our AI crash analysis got a 401 crash wrong"
color: rgb(61, 220, 132)
date: 2026-12-21 12:00:00 +0900
tags: [DroidKnights, Android, Crashlytics, Kotlin, Coroutines, AI, ClaudeCode, Codex]
---

> About 8 minutes. This post covers one case from my Droid Knights 2026 talk in more detail: a crash where our AI analysis named the wrong cause, and what we changed in the analysis skill afterwards. The whole talk is summarized in the [Korean post]({% post_url 2026-12-21-crash-auto-pipelines %}).

## How the pipeline works

When a new Android crash shows up in Crashlytics, a pipeline prepares the first round of work before anyone looks at it.

1. Firebase Alerts sends an event when Crashlytics detects a new issue.
2. A Cloud Run function collects the stack trace, logs, device info and recent user actions from BigQuery and GA4.
3. The function creates a Jira ticket with that data.
4. GitHub Actions runs Claude or Codex with our `analyze-crash` skill. The skill posts an analysis comment on the ticket. If the crash looks fixable in our code, it also opens a Draft PR.
5. The developer who owns that code reviews the PR, changes what is needed and ships it.

We run this on our production Android app. The median time from a crash’s first occurrence to a Jira ticket is 4 minutes. The median time to a fix ready for review is 41 minutes, not counting review and release. From April to September, about half of the AI fix PRs for analyzed Android crashes were merged. The latest Android release has a 99.99% crash-free rate. That rate comes from the whole team’s stability work, so I don’t count it as a result of the pipeline alone.

## What did the analysis say about the 401 crash?

The crash was an `HttpException` for a 401 response. The stack trace had only Retrofit, OkHttp and coroutine frames. It had no frames from our app code.

The analysis comment explained it like this.

> After the session expired and the user returned to the app, the screen’s `lifecycleScope` was waiting for the token refresh API. The screen closed before the response arrived, so the coroutine was cancelled and the 401 could not be delivered to it. The exception was then thrown on the OkHttp callback thread.

The proposed fix was to move the token refresh from the screen’s scope to an app-wide scope.

The explanation had an order of events, a mechanism and a reasonable fix. I still needed to check one thing: does a cancelled coroutine turn a late exception into a crash?

## How did we reproduce it?

1. We checked out the app version from the ticket and pinned the library versions it shipped with: kotlinx.coroutines 1.9.0, Retrofit 2.10.0 and OkHttp 4.12.0.
2. We made a Retrofit `suspend` call return 401.
3. We tested two conditions. In condition A, the coroutine is cancelled before the response arrives, as the analysis comment described. In condition B, the coroutine stays active and the caller does not handle `HttpException`.
4. For each condition, we checked whether the exception reached the OkHttp callback thread, the `UncaughtExceptionHandler` and the `CoroutineExceptionHandler`. Then we compared the stack trace with the one in the ticket, down to line numbers.

A simplified version of the two conditions:

```kotlin
// Condition A: the screen closes before the 401 arrives
server.enqueue(MockResponse().setResponseCode(401).setHeadersDelay(1, SECONDS))
val job = screenScope.launch { api.refreshToken() }
delay(100)
job.cancel()
// Result: no exception handler receives anything. The late 401 is ignored.

// Condition B: the coroutine stays active, the caller only catches app errors
server.enqueue(MockResponse().setResponseCode(401))
screenScope.launch {
    try {
        api.refreshToken()
    } catch (e: AppError) {
        showSessionExpired()
    }
}
// Result: HttpException is not caught, and the stack trace matches the ticket.
```

In condition A, the exception did not reach any handler. The late 401 was ignored, and the only effect was that the token refresh result was lost.

In condition B, the stack trace matched the ticket, including `KotlinExtensions.kt:53` and `OkHttpCall.java:164`.

So coroutine cancellation did not cause this crash.

## What caused the crash?

1. The first request got a 401, so the auth interceptor refreshed the token and retried the request.
2. The retry also got a 401.
3. The retry response was passed up as an `HttpException`. It was not converted to our app error type.
4. The caller only caught our app error types, so nothing caught the `HttpException` and the app crashed.

The token refresh code had a `catch (Exception)`, but it did not cover the conversion of the retry response.

The fix converts a failed retry into our app error type.

```kotlin
val retried = retryWithNewToken()
if (retried.code >= 400) {
    throw retried.toAppError()
}
return retried
```

We added a regression test with MockWebServer. It returns 401 twice and uses the real OkHttp client, the real auth interceptor and a real Retrofit `suspend` call. The test checks that the caller receives our app error type and that exactly two requests were sent. A second test covers the case where the retry returns 200.

We kept the app-wide scope change from the AI’s PR, because it fixes a separate bug: the token refresh result was lost when the screen that started the refresh closed. It does not fix this crash, and the PR description says so.

## Why did the skill pick the wrong cause?

### The stack trace showed where the exception was created

The stack trace had Retrofit’s `KotlinExtensions$await`, OkHttp’s `onResponse` and a `ThreadPoolExecutor` thread, and no app frames.

The stack trace is recorded when OkHttp creates the `HttpException`. After that, the coroutine resumes with the exception, and our caller fails to catch it. Neither step adds frames to the stack trace, so the caller that failed is not in the stack at all. The skill searched the code around the frames it could see.

### None of the crash types covered this case

The skill sorted crashes into six types: null and type errors, lifecycle, concurrency, ANR, native and third-party, and serialization. Each type starts from something in our code, like a lifecycle callback or shared state.

This crash involved coroutines, a callback thread and a network call, so lifecycle and concurrency were the closest types. A screen-scoped coroutine that is cancelled when the screen closes fits both. No type covered an exception that is passed to a coroutine and not handled by the caller, so the skill never checked for it.

### The explanation included a real bug

The token refresh did run in the screen’s scope, and closing the screen did cancel it. In that case the refresh result was lost. The skill found this bug next to the crash and treated it as the cause of the crash. Because part of the explanation was correct, the rest was harder to question.

### The skill was not required to reproduce the cause

The analysis step ended when the explanation matched the evidence. The stack trace matched a cancellation explanation, so the analysis stopped there. Running condition A on the crash version would have ruled it out, but the skill did not have that step.

The proposed fix also looked reasonable. Moving the refresh to an app-wide scope improves the code, and nothing in the diff shows that the crash would still happen.

## What did we change in the skill?

We added a seventh crash type, T7, for async uncaught exceptions. A crash is T7 when the stack trace has no app frames and matches patterns like `HttpException` with `KotlinExtensions$await`, or `onResponse` with `ThreadPoolExecutor`.

For T7 crashes, the skill now changes two phases.

1. Search: it does not start from the location in the stack trace. It finds the callers that could have received the exception and works back from there.
2. Analysis: it only accepts a cause that reproduces on the app version where the crash happened. In this case, the cancellation explanation would have been rejected at this step.

When an AI crash analysis gives you an explanation that sounds right, what do you check first?

The slides are on [Speaker Deck](https://speakerdeck.com/veronikapj/crash-auto-pipelines). The [Korean post]({% post_url 2026-12-21-crash-auto-pipelines %}) covers the whole pipeline and two more cases.

*This post was organized and polished with Claude in Claude Duet, based on the talk materials.*
