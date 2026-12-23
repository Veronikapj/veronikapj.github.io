---
layout: post
title: "Mirror, mirror: predicting Android crash spikes from the first report"
color: rgb(61, 220, 132)
date: 2026-12-23 19:30:00 +0900
tags: [DevFest, Android, Crashlytics, AIAgent, Koog, Kotlin]
---

<nav class="lang-switch" aria-label="Language">
  <a href="{% post_url 2026-12-23-crash-physiognomist-agent %}" lang="ko" hreflang="ko">한국어</a>
  <span class="is-current" aria-current="page">English</span>
</nav>

> About 15 minutes. In short:
>
> - An LLM agent reads the first report of a new Android crash and predicts whether it will reach 5 or more occurrences within 7 days.
> - Its verdicts improved once I passed it operational data (version adoption, call paths, release history) and let Kotlin code clamp the final grade.
> - On about 100 past crashes, it caught both early-rollout crashes that spread and cut about 20 false alarms, but it still missed 3.

This post walks through how the agent got there, from three early errors to the two experiments we put on hold.

I presented this at GDG Incheon DevFest 2026 on December 12, 2026. DevFest is a developer conference that local Google Developer Groups run each year. The Korean title of the talk compared the agent to *gwansang*, the Korean tradition of reading someone’s future from their face, and the mirror question below plays on the same idea.

## Why ask about a single crash?

After we ship an app update, our team channel gets an alert: one new fatal issue.

A mobile app can’t be rolled back like a server. So we roll out over several days, to 1%, then 5%, then 50% of users.

At DroidKnights 2026, an Android developer conference in Korea, I talked about how our team automated the work after a crash alert. A pipeline creates a Jira ticket, an AI skill posts a root-cause analysis, and it opens a Draft PR when the fix looks clear. The [post on one case from that talk]({% post_url 2026-12-21-ai-crash-root-cause-was-wrong %}) explains the pipeline in English.

Even with that pipeline, my first question about a one-crash alert isn’t the cause. It’s whether to stop the rollout or keep watching.

So I tried handing that question to an agent.

The agent is a personal agent I run at work, built with Kotlin and JetBrains Koog. It usually answers internal questions by finding specs, code and PRs, and it keeps notes on work context. It already read our code and context, so I expected it to handle this question well too.

Koog is JetBrains’ framework for building AI agents in Kotlin, and the agent calls a Gemini Flash model through it. Each tool is a plain Kotlin function with a description, and the LLM picks a tool by reading those descriptions. A tool from the internal workshop version looks like this:

```kotlin
@Tool("knowledgeSearch")
@LLMDescription(
  "Searches saved documents. Use it when you need to find a document."
)
fun knowledgeSearch(query: String)
```

In production, the agent has seven tools: four for documents (Confluence, GitHub Wiki, a knowledge store and vector search) and three for code (code flow, code search and PR history). A router picks one or two of them per question. Code also controls the flow. If a search returns nothing, the agent replies that it found nothing, without calling the LLM.

For crash-spike prediction, I added one extension to this same agent. The rest of this post is about that extension, where Kotlin code decides what the LLM sees and checks what it returns.

## What went wrong in the first version?

At first, I passed only the stack trace and a cause summary, and asked:

> “Mirror, mirror on the wall, will this crash spike today?”

The answers were hard to trust. Three early errors came one after another.

### Error 1. No output for days

I asked for JSON so the code could read the grade and the percentage, and set `maxTokens` to 300. The reasoning (Thinking) model spent part of those 300 tokens on its internal reasoning, so the JSON was cut off. When parsing failed, the code returned `null` without a log. For several days I didn’t know it was failing.

### Error 2. The most used OS called “unreleased”

After I removed the token limit, the agent wrote that Android 16 was “limited to an unreleased OS (few devices exposed)” and rated the risk low. I had passed an environment table and the stack, but no OS share. So the model judged from what it had learned as of 2024. Android 16 is the most widely used OS version today, and you don’t need to open GA4 to know that.

### Error 3. “Imminent spike, 95%” for one crash

A few days later, the agent sent a 95% imminent spike warning for a crash with a single occurrence. The crash came from the initialization code of an external SDK (okhttp3), which runs every time the app starts. It failed while parsing `"application/json"`, a valid constant.

The agent reasoned that an initialization path would reproduce for everyone. The next morning there were no new occurrences, and the crash went away without any action.

All three errors came from passing only the stack, without the operational data needed to judge it.

## What was I asking the agent?

Before changing the prompt, I looked again at what I was asking.

### Are fix priority and spread speed the same question?

“Judge the risk” mixed two questions.

- **Priority (worth fixing)**: Is this bug worth fixing? This is about quality, difficulty and maintenance.
- **Spike risk (spread speed)**: How fast will it spread in this rollout? This decides whether to stop the rollout.

A merged fix PR doesn’t change the spike risk until it ships. So I narrowed the question to spread speed only.

### Can the question be a number?

“Will it spike?” was too vague to check whether a prediction was right. So I changed the question.

- **Before**: “Is this crash at risk of spiking?”
- **After**: “What is the probability (%) that it reaches 5 or more total occurrences within 7 days?” (If it already has 5 or more, the report shows “already N”.)

I set the threshold at 5 to separate one-off crashes that stop at 1 or 2 from crashes that can spread.

### How often do new crashes spike?

With the question set, I tracked about 100 new fatal issues from Android Crashlytics over the last few months, 7 days each.

![About 4% of new crashes reached 5 or more in 7 days](/assets/img/posts/crash-physiognomist-agent/en/spike-base-rate.png)

The real rate is 4%, but without that number the LLM played safe and gave 50% or 95%. That is also why it called most crashes a spike while the question was vague. So I set 4% as the base rate, defined grade ranges and put them in the prompt.

That 4% comes from about 4 of roughly 100 issues, so it is a rough base rate. It is still much closer to what happened than the 50% or 95% the LLM guessed without it.

| Grade | Range |
| --- | --- |
| Low | under 5% (base rate 4%) |
| Medium | 5–14% |
| High | 15–39% |
| Imminent spike | 40% or more |

Without evidence, the agent starts from 4%.

## What can’t the stack answer?

When I get a crash alert, I check operational data along with the stack: version adoption, the call path and the change history. So I gave the agent the same questions I ask, with the data that answers them.

| Level | A question the stack can’t answer | Operational data passed with it |
| --- | --- | --- |
| Level 1 | What share of users is on this version, and is the OS really a minority? | GA4 real-time version adoption and OS share |
| Level 2 | Does this function reach a core flow (home, checkout)? | Static call graph, traced backwards |
| Level 3 | Is this code new in this release, or older code? | Release history (±15-line tracking, master, version catalog) |

### Level 1. Version adoption and OS share

For adoption, I passed the share of today’s active users who are on this version, measured in real time from GA4 in BigQuery. This differs from the rollout percentage set in Play Console. Even when Play Console opens a release to 1% or 5%, adoption lags until users update and open the app.

Passing only the adoption number caused another misjudgment. The same 0.0% can mean opposite things.

![The same 0.0% can mean opposite things, depending on the version](/assets/img/posts/crash-physiognomist-agent/en/zero-percent.png)

So along with adoption, I also passed whether the version is the latest, the main or an old one.

The OS misjudgment stopped after I passed GA4’s real-time OS share as is. The output changed from “limited to an unreleased OS” to “the most used OS among our users”. Before that, I had added “don’t guess whether an OS is released” to the prompt, but the misjudgment continued. I also tried a table of OS release dates as constants in the code, but I had to update it by hand for every new OS.

![The OS misjudgment stopped once we passed the real share](/assets/img/posts/crash-physiognomist-agent/en/os-fix-steps.png)

### Level 2. Which screens use this function?

One function in the stack doesn’t tell you whether the crash reaches the core purchase flow. Take a shared function like `PriceFormatter.format()`. You have to trace its callers back to know whether it reaches core flows like home, cart and checkout, or only general screens like notices.

![The stack shows one line, but its callers show which screens it reaches](/assets/img/posts/crash-physiognomist-agent/en/call-path.png)

For this tracing, we extract a static call graph in advance. At build time, static analysis saves the call relations of every function in the app (who calls whom) to a SQLite DB, so it doesn’t affect app performance. When a crash comes in, the code reads three numbers from it and passes them to the LLM.

1. The number of call sites of this function
2. The number of screens reachable within 4 levels
3. Whether it reaches a predefined core flow (home, cart, checkout)

When we ran it, the code couldn’t find more than ten crashes in the call graph. The names in the call graph and in the stack were different.

The call graph stores the original names from the source code, such as `OrderViewModel.loadCart()`.

The top of a real stack shows names changed by lambdas or R8 optimization, such as `OrderViewModel$init$lambda$0()`. So searching the call graph with the top line found no match.

So instead of using only the top line, the code now walks down the stack one line at a time.

![Walk down the stack one line at a time to find a name in the call graph](/assets/img/posts/crash-physiognomist-agent/en/stack-search.png)

1. If the first line isn’t in the call graph DB, skip it.
2. On the next line down, look for an app function with its original name. This alone found about 60% of the missed crashes.
3. If no line matches all the way down, keep only the part of the name before `$`. That leaves the outer screen class, such as `OrderFragment`, and the code links that class to the call graph. This found about 30% more.

Together, the two methods found about 90% of the missed crashes again.

### Level 3. Is this new code or old code?

The code in the “95% for one crash” case had been unchanged for two releases. It crashed once, on the main version that most users had, because of a runtime problem on one device. If old constant code were really broken, it would have crashed for everyone long ago.

So I also passed whether the crashing code changed in this release or existed before. Getting the change point right took three fixes.

#### Attempt 1. The file’s last modified date

At first, I used `git log -1 -- OrderViewModel.kt` to get the file’s last change. Line 120, where it crashed, had not changed for a year. But if someone added a banner for another feature this week, or cleaned up one import, the code classified the crash as new code.

```text
# Last commit for the whole file
$ git log -1 -- OrderViewModel.kt
# Result: a recent commit unrelated to the crash line, so it is judged new code

# OrderViewModel.kt (500 lines)
L001~020  import com.example.analytics...   # Yesterday: one import cleaned up
L120      processOrder(state)  // CRASH     # Unchanged for a year
L430      fun renderPromoBanner() { ... }   # This week: banner added
```

So the code now tracks only ±15 lines around the crash line with `git log -L`, and skips commits that changed only imports or the package declaration. With these two rules, the code mistook old code for new code far less often.

```text
# Track only ±15 lines around the crash line (L120)
$ git log -L 105,135:OrderViewModel.kt
# Commits that only change imports or the package declaration are dropped

L001      import ...                        # Out of range, not checked
L105~135  processOrder(state)  // CRASH     # Only commits that changed this range
L430      fun renderPromoBanner() { ... }   # Out of range, not checked
```

#### Attempt 2. The develop branch

I thought develop already had all of master’s history, so develop would be enough. It had two problems.

- After the code freeze, PRs for the next version keep merging into develop. PRs that weren’t in this release shifted line numbers, and the code treated stable code as new code.
- Urgent hotfixes that don’t reach develop right away were missing from the history, so the code couldn’t judge them.

So I stopped guessing from develop. The code now reads the release and hotfix commits that were merged into master. This gets the real source of the crashing version and the number of releases since the code shipped (release distance). It also picks up hotfixes that weren’t on the release calendar.

In one release, a PR merged into develop after the freeze made the verdict “High”. With master, the verdict became “STABLE for 4 releases, Low”.

![Reading master merge commits left only the code that shipped](/assets/img/posts/crash-physiognomist-agent/en/develop-vs-master.png)

#### Attempt 3. External SDK crashes with no app code

When I ran this logic on the external SDK initialization crash (okhttp3) from earlier, it couldn’t reach a verdict, because the stack had no app frames. So for external SDK crashes, the code reads the version in use from `libs.versions.toml` and checks on master how long that version has been used. It doesn’t look at why the version was changed, only at how many releases in a row it has been used. The okhttp3 version had been the same for two releases, so the code correctly classified the crash as old code.

At each level, the misjudgments went down once the matching operational data was passed along.

## How much of the LLM’s grade should code decide?

Criteria written in the prompt didn’t make the LLM follow them. I passed all the operational data and even wrote “If the code is old and there are only 1–2 occurrences, cap the grade at Low.” The output was still “Imminent spike, 85%”.

So the LLM now only summarizes context, collects clues and explains them in plain language, and Kotlin code enforces the criteria. The code filters out unreleased builds before the LLM call. After the answer comes back, it clamps the risk between a floor and a ceiling.

![Code runs before and after the LLM](/assets/img/posts/crash-physiognomist-agent/en/guardrail-order.png)

The run order is:

1. **Filter before the call**: Crashes from pre-release QA and RC builds and from internal emulators come into the same Crashlytics. GA4 shows their adoption as 0.0%, which triggers a false “early spike”. So the code first filters out unreleased builds with four checks: the release calendar, master merge tags, GA4 adoption and whether the device is an emulator. DEV builds skip the prediction. QA builds get a separate “pre-release defect” alert.
2. **LLM reasoning**: The LLM summarizes the cause and estimates the grade.
3. **Clamp to a floor and a ceiling**:
   - Floor: If the latest version has under 5% adoption and has already crashed, the crash is happening at a high rate among the few users on it. In past data, every crash in this condition spread to tens or hundreds of occurrences within 7 days. So the grade is at least High.
   - Ceiling: If the code is old, or the version is already above 50%, and there are only 1–2 occurrences, about 2% of such crashes reached 5 or more within 7 days. So the grade is at most Low.
   - Between 5% and 50%, the code doesn’t cut anything and leaves the overall judgment to the LLM.

The clamp is an 11-line pure function.

```kotlin
fun applyGuardrail(
  v: Verdict, e: Evidence
): Verdict {
  val lvl = when {
    e.isEarlyRollout() -> maxOf(v.level, HIGH)
    e.isOldCode() && e.isQuiet() -> minOf(v.level, LOW)
    e.isWideQuiet() -> minOf(v.level, LOW)
    else -> v.level
  }
  return v.copy(level = lvl, pct = lvl.clamp(v.pct))
}
```

If the LLM returns “Imminent spike, 85%” and the ceiling condition applies, the code sets it to “Low, 4%”. However the prompt changes, the final grade goes through this function.

### When does the ceiling not apply, and what is classified first?

Old code can still depend on external input such as server responses, external SDKs or Remote Config. If it also sits on a core flow such as home, cart or checkout, the code doesn’t lower it to the ceiling. It keeps the probability and adds a separate warning, because a changed server value can make the crash spike on every version at once. The code detects this case from the packages in the stack (okhttp, gson and so on).

Before passing the stack to the LLM, the code also sorts the crash into one of five crash categories, based on the exception type and the stack pattern.

The code classifies first because one occurrence spreads differently depending on its cause. A defect in app code grows as more users pass through that code. A broken install rarely spreads beyond that one device. With only the stack, the LLM can’t tell these apart, and it may rate an OS or device crash high as if it were an app code problem.

| Crash category | Example exceptions | How it tends to spread |
| --- | --- | --- |
| General code defect | NPE, IllegalStateException | It depends on which user path the code is on. On a main path such as a core flow, it rises fast. On a minor path with complex conditions, the urgency can be a little lower. |
| Conditional | OOM, lifecycle related (checkStateLoss) | It happens only when memory is low or a screen transition hits the wrong timing, so it grows slowly. |
| OS system cause | Binder, Parcel | It clusters on certain OS versions or devices, regardless of app code. |
| Broken install | NoSuchMethodError on the app’s own class | The same Gradle build can’t produce this error, so it appears only on one or two devices with a broken install. |
| Missing OS API | API link errors on an old OS | It happens only among users of that old OS and doesn’t spread beyond them. |

The general code defect row is what we saw while running the agent. The other rows are tendencies commonly seen for each type. For any type, the urgency depends on whether the crash is on a main path or a minor one.

The code passes the classification to the LLM as a hint, such as “This crash may be an OS system error.” General code defects and conditional crashes also get a hint to focus on screen lifecycle and state changes. The code guardrail applies the early rollout and core flow rules as is to those two categories. For OS and device causes, it lowers the strength of the verdict so they aren’t inflated into app code problems.

With these changes, the Slack report now shows the verdict together with its evidence. The report has three parts.

1. **Cause summary and grade**: A one-line cause summary sits at the top, with the grade after the code’s correction.
2. **Path, adoption and category evidence**: It shows which screens the code leads to, the adoption of the version that crashed and the crash category. From this evidence, the owner can confirm or dispute the verdict in 5 seconds.
3. **Linked fix PR**: The code attaches the related fix PR and its author.

The old alert showed only a probability, with no reason behind it. Now the owner sees the context, the evidence and the PR in one place and decides from there. The LLM summarizes the context, and the code handles the clear rules.

## Why did we put the extra experiments on hold?

### How did the new rules do on past data?

We applied the new rules to about 100 past new fatal issues.

- **Early rollout (under 5% of users on the new version)**: The rules caught both crashes that spread as High. One of them had been Low under the old rules.
- **Near the end of rollout (50% or more)**: The rules lowered about 20 “Medium” verdicts on crashes that didn’t spread to Low, which cut false alarms. They missed no new crash.

Still, 3 of the crashes fixed at Low grew to 5 or more users within a week. All three had one occurrence on the first day, on a version already installed by more than half of users. In that condition, the code sets Low no matter what the LLM receives.

| Crash | First-day verdict | A week later |
| --- | --- | --- |
| Filter condition crash | 1 occurrence, Low | more than ten users |
| Single Pixel model crash | 1 occurrence, Low | 5 or more users |
| Wishlist screen crash | 1 occurrence, Low | 5 or more users |

I wanted to see whether we could catch edge cases like these.

### Two experiments to catch the 3 missed crashes

To catch these 3, I made two hypotheses. For each one, I reran about 100 past new fatal issues and compared the results with the current rules.

1. **What if we pass the full AI root-cause comment?** Today we pass only its one-line summary. The full text also describes the conditions under which the crash happens. For a crash that happens “only with zero filters”, I hoped the agent could judge how common that condition is.
2. **What if we pass the usage of the crashing screen instead of the version?** This targeted cases like the wishlist screen crash, where the version was widely installed but the screen itself was rarely used.

#### Experiment 1. Passing the full AI root-cause comment

With the full text, the agent caught no new spikes, and false positives went up by 7.

The AI analyzer that writes the comment looks at one crash and writes the cause from the stack and the code, without usage data. So the text explains why the app crashed, but not how common the condition is.

Some crashes that looked rare from the text spread widely.

- **A crash “only with zero filters”**: It was judged rare, but it hit more than ten users within a week.
- **A crash called “a one-off with the S Pen”**: It hit dozens of users in two days.

It caught no new spikes and only used more tokens, so we decided not to pass the full text.

#### Experiment 2. Passing screen usage instead of version usage

With screen usage, the agent caught 1 more crash, the wishlist screen crash. Fewer than 1% of users open the wishlist, so version usage alone couldn’t show it. But false positives went up by about 10.

When I traced the cause, I found that GA4 didn’t record screens per tab. Main tabs such as home, category, search and my page all switch inside one screen, MainActivity. GA4 records screens per Activity, and our app didn’t log tab switches.

So GA4 counted a crash from any tab under MainActivity, which most users pass through, and screen usage couldn’t separate the crashes. To try screen-level prediction again, we first need to log tab switches.

![Every tab was recorded as MainActivity, so screen usage could not separate crashes](/assets/img/posts/crash-physiognomist-agent/en/main-activity.png)

### Why we held it: BigQuery scan cost

BigQuery charges by how much data a query scans. Counting versions reads one column, `app_info.version`. The screen name sits inside the `event_params` array of every GA4 export row, so counting screens has to unnest every row of the day, about 15 times more data. Even with a cached daily batch, that is a fixed monthly cost for 1 new spike caught and about 10 new false positives, so we put it on hold.

![Counting screen usage scans about 15x more data in BigQuery](/assets/img/posts/crash-physiognomist-agent/en/bigquery-scan.png)

## Next question: will this PR crash after merge?

So far, the agent predicted a spike from the first alert for a new fatal issue, after the crash had happened. After two months of running it, I began to think we could ask the same question earlier. When a PR is opened, we could first ask whether it has code that may crash after merge.

> “Mirror, mirror on the wall, will this PR crash after merge?”

The data and code we built for crash prediction also work at PR time.

1. **Static call graph**: It computes whether the changed code reaches a core flow.
2. **Change history and dependencies**: It checks whether the code was changed recently and which external SDKs and dependencies it uses.
3. **Code guardrail and validation**: Base rates and rules prevent false positives.

## Closing

The agent still misses edge cases like the 3 crashes above. For now, its criteria come from operational data and code, not from prompt tuning. The last slide of the talk said:

> The LLM is the mirror, data brings the evidence, and code sets the limits.

Thank you again to everyone who came to the talk late on a Saturday afternoon.

*This post was organized and polished with Claude in Claude Duet, based on the talk materials.*
