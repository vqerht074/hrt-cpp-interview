# Hudson River Trading C++ Interview: How Deep Does the C++ Go, What Rounds to Expect, and How to Prepare (Real Questions From Recent Candidates)

The Hudson River Trading C++ interview goes deeper into how code actually runs than most finance coding interviews. The structure itself is conventional: an online assessment, one or two phone screens, then a superday of three to four rounds at about 75 minutes each. The content is what separates it. Candidates who reached offers in 2025 and 2026 report floating point representation, bit manipulation, operating system basics, networking, and data structure internals like balanced BSTs and k-d trees, all stacked on top of LeetCode-medium coding in C++.

That tracks with the firm. HRT was founded in 2002 by Harvard and MIT graduates in computer science and math, and it builds nearly everything in-house, from network switches and FPGA systems to the trading algorithms. Its own engineering blog opens with the line "we're all Coders at HRT." It's a multi-asset market maker quoting equities, options, futures, fixed income and crypto across more than 200 markets, with offices in New York, Chicago, Austin, Boulder, London, Singapore, Shanghai, Mumbai and Dublin. Low-latency C++ is the product, and the interview checks whether you can write it and explain what happens under the hood.

> **Short version:** the offer reports share a common prep recipe: fast, clean medium-level coding (C++ preferred but not mandatory), simulation-style problems, and systems fundamentals you can explain at the machine level. For the pattern side of the coding rounds, 👉 [AlgoMonster's current plans and practice library](https://algo.monster?fpr=li69) organize the recurring problem types into flowchart templates you can drill before your OA lands.

## The process, round by round

HRT runs separate tracks (Quantitative Researcher, Algo Developer, Software Engineer, Quant Trading), and the Algo Dev roles were renamed "Quant Research & Trading" for the 2027 cycle. The math-to-coding mix shifts between tracks, but the skeleton for software roles is consistent:

| Round | Length | What candidates report |
| --- | --- | --- |
| Online assessment (CodeSignal/HackerRank) | Timed | 3 problems in a 90-minute SWE OA; 4 questions in 70 minutes for 2027 Algo Dev, mostly easy to medium |
| Phone screen 1 | 30–60 min | SWE: coding in C++ or Python. Algo Dev: probability and expected value plus coding in one sitting |
| Phone screen 2 (some candidates) | ~60 min | C++ fundamentals and how the computer works (SWE track) |
| Onsite / superday | 3–4 rounds, ~75 min each | Data structure internals, OS, networking, coding, system design |
| Recruiter / fit | Varies | Background and motivation, often interleaved with technical rounds |

HRT's own blog describes the SWE process as a take-home test, roughly two phone interviews, and a full day of back-to-back onsite interviews, virtual or in person. Recent candidate reports match, with the take-home usually landing as a timed CodeSignal or HackerRank assessment. Some people get the test automatically right after applying; others get it after a resume screen.

## The online assessment: what a real one looked like

One 2026 software engineer candidate who received an offer described a 90-minute CodeSignal with three problems, C++ and Python both available:

1. **Order book matching.** Given a list of buy and sell orders with price, quantity and type, match a buy against a sell whenever the buy price is at least the sell price, and return the total executed volume. The approach that scored: sort each side and run two pointers. The recruiter later said this problem carried the highest weight, and that candidates who used two pointers scored higher than those who reached for heaps, which read as overengineering.
2. **Sliding window replacements.** Given a string and a window length k, find the minimum number of character replacements so every contiguous length-k substring has all distinct letters. For "aabbcc" with k = 3, the answer is 2.
3. **Optimal trade execution.** A Best Time to Buy and Sell Stock IV variant: at most k transactions, at most one share held, maximize profit. That candidate reports HRT recycles this problem structure with different narratives, so know both the k ≥ n/2 shortcut and the O(n·k) dynamic programming recurrence cold.

Grading was weighted: problem 1 heaviest, problem 3 the tiebreaker. The onsite invite came 8 business days later.

Details worth copying before your own attempt:

- The C++ runner has full standard library access. Use `std::accumulate`, `__builtin_popcount` and friends instead of rewriting them.
- CodeSignal quirks cost real minutes if you first meet them during the timed attempt: no autocomplete, strict timeouts, different stdin formats on array problems.
- Test cases were sparse on some HRT assessments. One candidate's instructions said to write their own test cases, so budget time for that.
- Leave at least 35 minutes for the last problem. A half-finished problem 3 cost more than a perfect problem 2 followed by nothing.

The OA also leans quantitative. A frequently reported task style is filtering sets of timestamped trades and calculating profits, which rewards clean data handling over clever tricks. For the 2027 Algo Dev internship, candidates describe 4 LeetCode-style questions in 70 minutes, mostly easy to medium; some 2026-cycle candidates had 3 questions in about 150 minutes.

## Phone screens: C++ fluency on SWE, probability simulations on Algo Dev

SWE candidates in the 2027 cycle describe a 30-minute coding interview in C++ or Python (a Singapore intern candidate reported 45 minutes). One New York candidate got a task to modify a function inside a class within a given codebase, which tests whether you can read unfamiliar code, not just write from a blank file. Candidates who got a second screen describe computer science fundamentals, operating systems in particular. The 2025 full-time reports put the first screen around an hour: coding plus floating point questions, bit manipulation, a basic union-find application, and OS basics with a C++ implementation.

Algo Dev screens mix probability and statistics with coding. One October 2026 report describes two probability and expected value problems with numerical answers plus a two-part coding problem, all inside a single 60-minute screen. A recurring format: answer a probability question, then write a small Python simulation to check your answer. Another reported task is building an estimator and saying whether it's biased, and one Algo Dev intern candidate got a market making game with follow-ups after a coding question.

Two track differences worth knowing. The coding portion of Algo Dev screens sits around LeetCode medium, and per a December 2025 report, Algo Dev interviews do not include operating systems or systems questions; those come up in SWE interviews.

## The superday: 75-minute rounds that go under the hood

An intern candidate who received an offer in October 2025 described four rounds of about 75 minutes each: balanced BSTs, k-d tree internals, operating systems and networking. Another candidate reached the final round and got a design question on routing network packets between one hub and several node servers. An intern in Atlanta was asked to implement a Lines and Squares game in C++ and said debugging inside the short slot was the hardest part. A Canadian intern was asked how a function works under the hood, meaning call stacks, frames, and what the machine actually does.

One caution from an April 2025 final-round report: that candidate felt some C++ questions were dated, and their C++20-flavored answers confused the interviewers. Write plain, standard C++ and narrate what you're doing. This is a venue for clarity, not for showing off the newest standard's features.

If you're comparing against the quant tracks: the general HRT onsite runs around five one-on-one rounds covering coding, probability, expected value games and data analysis. Reported examples include live-coding a poker simulation to find the best hand in 45 minutes, and deriving an optimal strategy in a dice or card game before validating it with code. The probability question that keeps circulating in HRT prep: Romeo and Juliet each arrive at a random time between 0 and 1 hour, uniformly and independently, and the first to arrive waits 15 minutes. The probability they meet is 1 − (3/4)² = 7/16, from the geometric picture of the unit square where |X − Y| ≤ 1/4.

## What HRT officially screens for

HRT's own engineering blog lists the criteria for SWE and Algo Engineering roles:

- **Programming skills:** idiomatic code with modern syntax, efficient use of resources, readable and well-commented.
- **Systems-level knowledge:** memory, I/O, process management. Can you explain what's happening under the hood?
- **Problem-solving:** breaking an unfamiliar problem down and working toward an answer incrementally.
- **Collaboration and teachability:** taking hints well, staying open to a different approach, and applying earlier feedback to later questions.

The same post tells candidates to be upfront about needing five minutes of quiet time, thinking out loud, changing approach, or backtracking after a mistake. If you've seen the problem before, say so; the blog explicitly names honesty and integrity there. Silence reads as being stuck, so narrate while you type. Two more official notes: the take-home allows books and the internet as a language reference, coding style isn't super important for that particular challenge, and the sample tests provided are not comprehensive. Your recruiter's briefing is the primary source of truth on format.

## How to prepare, round by round

The prep combination that shows up across successful candidates has three parts: green book style probability and expected value practice, fast and clean coding on medium-to-hard simulation-style problems, and the habit of validating a strategy in code. The math itself is largely standard, mostly green book variations. What differentiates candidates is speed and how clearly they explain their reasoning while applying it.

For the C++/SWE track, add systems fundamentals: floating point representation, bit manipulation, OS basics, and how a function call executes on the machine.

| Round | What to drill |
| --- | --- |
| OA | Pattern recognition and speed on medium problems; simulation-style tasks like trade processing |
| SWE phone screen | C++ fluency, floating point, bit manipulation, reading an unfamiliar codebase |
| Algo Dev phone screen | Probability with numerical answers, then a Python simulation to verify |
| Superday | Data structure internals (BST, k-d tree), OS, networking, system design |

Where AlgoMonster fits: the OA and coding rounds are pattern-recognition tests under time pressure, and that's the specific thing it optimizes for. AlgoMonster organizes coding interview problems by pattern and drills the recognition step with flowchart-style templates, which maps well onto HRT's medium-difficulty, simulation-flavored OA. It will not teach you OS internals or the C++ memory model; pair it with a systems refresher if you're on the SWE track. 👉 [Drill the pattern templates on AlgoMonster](https://algo.monster?fpr=li69) so the recognition step is automatic when the clock is running.

## Timing, offices, and how long the process takes

HRT posted its summer 2027 internships and full-time roles for 2027 graduates on 13 July 2026, with no stated closing dates. For the summer 2027 Algo Dev internship, candidates received the coding test in July and August 2026, with first-round interviews running August through October.

Several candidates describe about three weeks from application to the end of the process; others report seven. The final round was described as virtual until September 2026 and as onsite since then. Internships keep spreading across offices: London joined New York and Singapore for summer 2026, the Software Engineering internship adds Chicago for summer 2027, and the separate Algo Trader internship in New York ran for summer 2026 only. Explore HRT early-career programs made offers in March 2026, about a week later than the posted schedule in both London and New York.

## Quick answers to common questions

**Is the Hudson River Trading C++ interview all LeetCode hards?**
No. The 2027 Algo Dev test is mostly easy to medium, and SWE coding rounds report mediums, including one onsite that mixed a medium with system design questions. The depth comes from systems and internals questions rather than harder algorithms.

**Should I code in C++ or Python?**
If you can write clean, idiomatic C++, use it. One recruiter told a candidate directly that defaulting to C++ acted as a tiebreak signal, since HRT's engineers work in C++ and Python. Python is fine if your C++ is shaky, and Algo Dev simulations are commonly done in Python anyway.

**Do Algo Dev interviews include OS questions?**
Not per the December 2025 report. Operating systems and systems questions come up in the Software Engineering interviews.

**How long from application to offer?**
Roughly three to seven weeks based on 2027-cycle reports, and the OA can arrive automatically right after applying or after a resume screen.

Last decision rule. If you're targeting SWE, split your prep roughly 50/30/20 between fast medium coding, C++ and systems depth, and a light probability refresher. If you're targeting Algo Dev, flip it: probability with simulations first, coding patterns second, systems barely at all. Either way, run a few timed sessions on CodeSignal's actual UI before the real assessment, and pick your language in advance. The pattern-recognition side is the only part of this process you can fully control before the OA arrives, so 👉 [check AlgoMonster's current plans](https://algo.monster?fpr=li69) and get those reps in before your test window opens.
