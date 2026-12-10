<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="foreign99 — Production &amp; Demand Planning Analyst, AI, Development &amp; Data Science" src="./assets/banner-light.svg" width="100%" />
</picture>

## About

I'm a **Production & Demand Planning Analyst at Naturipe Farms**, combining **classic statistical and ML forecasting models** with **in-house data apps built through agentic development**.

As a tech-focused generalist across AI, software development, and data science, I focus on turning forecasting models and SQL/Python workflows into internal tools that planning and operations teams actually use every day.

Off the clock, I'm an average poker player who enjoys playing poker in my free time.

## Featured Open Source

### [PDF Libre](https://github.com/foreign99/pdf-libre) &nbsp;·&nbsp; `MIT` &nbsp;·&nbsp; `100% Client-Side` &nbsp;·&nbsp; `Agentic Development`

A fast, open-source, in-browser PDF editor, signer, converter, and compressor—zero backend, zero file uploads, and zero paywalls.

- **Forms & Signatures:** Fill interactive AcroForms or flat/scanned PDFs, stamp crisp vector marks (`✓` `✗` `•`), and draw, type, or upload signatures locally.
- **Convert & Compress:** Turn images into PDFs or export pages to PNG/JPG (bundled as `.zip` for multi-page docs), reorder/rotate/extract pages, and shrink files across three compression modes.
- **Local-First Privacy:** Runs entirely inside a browser Web Worker with strict Content Security Policy isolation so private documents never leave your device.

### [GTO Libre](https://github.com/foreign99/open-gto) &nbsp;·&nbsp; `AGPL-3.0` &nbsp;·&nbsp; `Runs in Your Browser` &nbsp;·&nbsp; `Agentic Development`

<img alt="GTO Libre home page. The headline reads Unlimited GTO practice, 100% free. Beside it a six-player poker table shows the share of hands raised from each seat, next to a 13 by 13 chart of starting hands with the ones the small blind raises in red." src="./assets/gto-libre-home.webp" width="100%" />

*Find the equilibrium. Take the edge.*

A free poker study tool for people who know the rules of No-Limit Hold'em and have never opened a solver. A solver is a program that works out how often each action should be used in a spot. GTO Libre shows its answers in plain words for six-player and nine-player cash tables with 100 big blinds each. There is no daily limit and no account, and it is for study away from the table: no overlays, no tools that read your screen and no hand importers.

#### The redesign

Version 1 has a new look: warm graphite with a champagne accent, Geist type, and a felt table with ivory four-colour cards. The hand chart is the main thing on any page that shows one. It uses two colours, red for the share of the time a hand is raised and dark for the rest, and a small dot marks hands where the two best choices are worth almost the same. Pages use the full width of the window on a desktop and are laid out for phones first. The logo cycles through the four suits when the app opens and stops on the diamond.

<p>
  <img alt="Chart for the hijack facing a raise from under the gun: fold 90%, call 3%, three-bet 6%, with each hand coloured by action." src="./assets/gto-libre-after-a-raise.webp" width="32%" />
  <img alt="Explore screen on a queen, nine, three flop, showing how often the button checks, bets a third of the pot or bets three quarters of the pot with each kind of hand." src="./assets/gto-libre-explore.webp" width="32%" />
  <img alt="Hand builder: a six-player table with the button seat selected and a grid of all 52 cards to pick from." src="./assets/gto-libre-hands.webp" width="32%" />
</p>

#### How it works

1. Pick a table size and tap a seat on the table. That seat's chart appears, and tapping a hand shows how often to raise it and why.
2. New players can start from the basics: two short lessons, on seat names and on how to read a chart, that take about five minutes.
3. Run a 20-hand drill. You choose raise or fold, the app shows how often the solver does each, and the hands you miss go on a list to play again.
4. Move on to hands where someone has already raised, then to the flop, turn and river.

Everything runs in the browser, and progress and saved hands stay on your device.

#### What is in version 1

| Screen | What it does |
| --- | --- |
| Opening charts | Which hands to raise when everyone before you has folded. Six-player tables at three raise sizes (2, 2.5 and 3 big blinds) and nine-player tables at 2.5 big blinds. |
| Charts after a raise | Fold, call or re-raise when someone raised before you, when you raised and got re-raised, and when you face an all-in four-bet. Six-player tables, first raise to 2.5 big blinds. |
| Preflop library | Choose each seat's action in turn and the next seat's chart appears, so you can follow one hand around the table. |
| Start from the basics | Two interactive lessons: the seats, and how to read a chart. |
| Common spots | Eight situations after the flop that come up again and again, such as top pair on a dry board or a flush draw facing a bet. You pick an action, then see what the solve does. |
| Practise | The 20-hand drill for opening hands and for hands after a raise. Answers are graded best, fine, rarely right or mistake, with accuracy kept per seat. |
| Explore | Type a flop and see the solved strategy for the raiser against the big blind, by hand strength or on the 13 by 13 grid, then follow the hand to the turn and river. The library holds 400 solves: 100 flops for each of four match-ups. |
| Hands | Record a hand you played on a table, card by card and bet by bet, then save it and replay it. |
| About | How the charts were computed, what the model assumes and where it is weak. |

The charts come from my own solves with the open-source [`cfr-poker-lab`](https://github.com/mortennordbye/cfr-poker-lab) engine, run through a [public fork](https://github.com/foreign99/cfr-poker-lab). None are bought or copied.

Status: version 1 is built and in final review, and has not been published yet. The [repository](https://github.com/foreign99/open-gto) (still named `open-gto`) holds the earlier version until release. The charts after a raise and the flop solves are still being checked, and Explore carries a preview label until that is done.

Planned after version 1: seven more lessons, spots for continuation bets and three-bet pots, and optional sign-in that keeps saved hands in your own Google Drive.

## Core Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=ffffff)
![SQL](https://img.shields.io/badge/SQL-1f6feb?style=flat-square)
![Snowflake](https://img.shields.io/badge/Snowflake-0277BD?style=flat-square&logo=snowflake&logoColor=ffffff)
![Microsoft Fabric](https://img.shields.io/badge/Microsoft_Fabric-0F766E?style=flat-square)
![Power BI](https://img.shields.io/badge/Power_BI-B45309?style=flat-square)
![Classic & ML Forecasting](https://img.shields.io/badge/Classic_%26_ML_Forecasting-238636?style=flat-square)
![Agentic AI Development](https://img.shields.io/badge/Agentic_AI_Development-6e40c9?style=flat-square)
![Business Process Automation](https://img.shields.io/badge/Business_Process_Automation-475569?style=flat-square)

- **Data, BI & Forecasting:** Python, SQL, Snowflake, Microsoft Fabric, and Power BI powering classic time-series and ML demand/production models and reporting.
- **In-House Data Apps & Automation:** Building internal planning tools with agentic AI workflows and automating repetitive business processes across reporting and operations.
- **Open Source:** Building practical, local-first browser software like [PDF Libre](https://github.com/foreign99/pdf-libre) and [GTO Libre](https://github.com/foreign99/open-gto).
