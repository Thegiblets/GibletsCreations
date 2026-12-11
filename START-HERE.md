# Start here: how I build

All my portfolio work follows **Mark, Cut, Show**: ask the right questions before any code, and keep proof in proportion to what's at stake. The repos are in `Repos/` and on [github.com/Thegiblets](https://github.com/Thegiblets).

## The order

| Step | When | Repo | Prompt |
| --- | --- | --- | --- |
| 0 | Starting anything | [mark-cut-show](Repos/mark-cut-show) | [AI-PROMPT.md](Repos/mark-cut-show/AI-PROMPT.md) |
| 1 | An idea is about to become a build: should I? | [mark-it-out](Repos/mark-it-out) | [AI-PROMPT.md](Repos/mark-it-out/AI-PROMPT.md) |
| 2 | The verdict is "build": how? | [cut-to-the-line](Repos/cut-to-the-line) | [AI-PROMPT.md](Repos/cut-to-the-line/AI-PROMPT.md) |
| alongside | Whenever AI helps | [show-your-work](Repos/show-your-work) | [AI-PROMPT.md](Repos/show-your-work/AI-PROMPT.md) |
| check | Before calling it done | [syw-health-checker](Repos/syw-health-checker) | [AI-PROMPT.md](Repos/syw-health-checker/AI-PROMPT.md) |
| review | Bringing an old idea over from JamesTheGiblet | [lens-review](Repos/lens-review) | [AI-PROMPT.md](Repos/lens-review/AI-PROMPT.md) |

Paste the prompt for the step you're on into an AI session. Each one asks questions first and waits for answers before any code.

## The questions, in one place

Before code:

1. What is it, who is it for, and what problem goes away?
2. Would anyone pay for it, or who does it need to convince? If neither, it's personal.
3. What's the worst that happens if it fails? (C0 cosmetic, C1 time lost, C2 money or data, C3 someone hurt)
4. How many hours and how much money, and when do I stop?
5. Is it all my own time, kit and material?
6. **Build, change, park or stop?**

Then, if it's a build:

7. What must it do? Each answer needs a test that could fail it.
8. What's the smallest version that works, and what comes after?
9. What did I choose not to do, and why?
10. What tools, and why those?

If you can't answer one, stop and find out.

## How much proof

| Class | Proof needed |
| --- | --- |
| C0 | It runs |
| C1 | Every requirement tested |
| C2 | Attacked on purpose, security tested, installed fresh |
| C3 | A safety case, and bench use only |

Don't add more than the class needs.

## The rest of this folder

- `Inbox/`: unprocessed captures
- `Active/`: work in progress
- `Repos/`: version-controlled work
- `Assets/`: shared resources
- `Archive/`: retired work
