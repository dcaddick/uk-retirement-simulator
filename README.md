# UK Retirement Simulator

An early-stage, transparent retirement-income modelling tool for approaching-retirement UK couples.

**Release status: Alpha 0.9.2.** The simulator is an estimate-only work in
progress, not financial, tax, legal or pension advice.

The version shown in the page header matches `CHANGELOG.md`. Quote it when
reporting feedback, since the app is distributed as a single file that users
save locally, and one saved copy is otherwise indistinguishable from another.

The version number and the release label are independent. The project is Alpha
and stays Alpha until that is changed deliberately: reaching any particular
version number does not on its own imply Beta. A future Beta label will require
definitive feedback from UK users and a separate review of the model's
assumptions and presentation.

The MVP models State Pension, simple private-pension drawdown, dated lump-sum
withdrawals, other recurring income (a defined benefit pension, an annuity,
rental income and similar), savings and cash in a deterministic annual
projection. Read the [model methodology](docs/MODEL-METHODOLOGY.md) for the
annual calculation sequence, assumptions and deliberate exclusions.

## What it helps you work out

- Roughly how long will our private pension, savings and cash last at the
  spending we want?
- When does each of us reach State Pension age, and what happens to the
  numbers either side of that?
- What happens if one of us plans to retire before the other?
- How does a planned one-off cost, like a car or a holiday, affect the rest
  of the projection?
- What does the same plan look like in today's money versus the actual
  future amounts?

## Getting started

Have these ready: each person's current age and planned retirement age, the
private pension balance and annual contribution for each person, savings and
cash balances, each person's State Pension amount and start age, and roughly
what the household would like to spend each year.

Open the simulator and fill in the **People**, **Returns and inflation** and
**Household** sections in the input panel on the left. It starts with a
fictional example scenario already filled in, so you can see how it works
before typing anything of your own. The chart and table on the right update
as you go.

## Open the simulator

[**Download UK Retirement Simulator**](https://github.com/dcaddick/uk-retirement-simulator/raw/master/uk-retirement-simulator.html)

[**Using a tablet? Open the simulator in your browser**](https://dcaddick.github.io/uk-retirement-simulator/)

Single HTML file, no installation, opens in a modern browser.

The hosted version is the same file, published straight from `master`. It exists
because saving and re-opening a local HTML file is awkward on a tablet, where
there is often no obvious file manager. Tap the second link and the simulator
runs; nothing to download and nothing to install.

Both versions behave identically and neither sends your figures anywhere.
Scenario data stays in the local storage of whichever browser you used, so a
scenario saved from a downloaded file does not appear on the hosted page and the
reverse is also true. Move a scenario between them with **Export JSON** and
**Import JSON**.

One difference worth knowing: the downloaded file makes no network requests at
all, which the test suite enforces. The hosted page is served by GitHub, so
GitHub sees ordinary web-request metadata including your IP address. It still
never receives the contents of your scenario.

## Run locally

No build step or server is required. Open `uk-retirement-simulator.html` directly
in a modern browser. The page is self-contained and makes no network requests.

The page opens in a dark theme; use **Light theme** in the header to switch.
The theme, the input-panel width and the chart height are remembered on this
device. Drag the divider between the inputs and the results to resize the
input panel, or focus it and use the left and right arrow keys. Drag the
divider below the chart to resize the chart, or focus it and use the up and
down arrow keys.

The starter scenario is fictional and illustrative, not statistically typical.
All assumptions are visible and editable in the page. Give the scenario a name
at the top of the Scenario panel; it is saved with the scenario and used as
the filename when you export. Use **Save locally** and **Load locally** to
store a scenario in this browser on this device, or use **Export JSON** and
**Import JSON** to move a scenario as a human-readable JSON file. Imported
files must match the MVP's two-person GBP scenario shape. Each lump-sum
withdrawal and other-income entry can be disabled without deleting it, to
compare a scenario with and without it.

Results are estimate-only outputs from the entered assumptions. This is not
financial, tax, legal or pension advice, and it does not model UK tax, National
Insurance, benefits, annuities, defined-benefit pensions, external investments,
law-specific limits, stochastic returns, mortality or survivor behaviour. The
[model methodology](docs/MODEL-METHODOLOGY.md) lists every deliberate
exclusion in full.

## Reading your results

- **Essential spending** is the household's minimum annual budget. **Preferred
  spending** is the higher amount the household would like to spend. Both are
  entered in today's money and increase with the configured inflation rate.
- The projection funds Preferred spending first from salary, State Pension and
  other income, then draws on private pension, savings and cash in the chosen
  order. A **shortfall** is reported for the first year even Essential
  spending cannot be fully funded from the available sources.
- **Today's money** shows every year's figures in current spending power, so
  an amount 20 years out is easy to compare with today's budget. Switch to
  **nominal pounds** to see the actual future amount before that adjustment.
- The annual table is the full audit trail: it shows exactly where each
  year's spending came from and what happened to every balance.

## For developers and reviewers

No build step or dependencies are required. [docs/MODEL-METHODOLOGY.md](docs/MODEL-METHODOLOGY.md)
sets out the calculation sequence and deliberate exclusions, [docs/TESTING.md](docs/TESTING.md)
covers the automated and manual verification checklist, and [CHANGELOG.md](CHANGELOG.md)
records every release. The approved starting design is in
[docs/superpowers/specs/2026-08-04-uk-retirement-mvp-design.md](docs/superpowers/specs/2026-08-04-uk-retirement-mvp-design.md).

Issues and feedback are welcome, though there are no guarantees of support or
maintenance at this Alpha stage.

## Licence

Licensed under the [Apache License 2.0](LICENSE). The software is provided on
an "AS IS" basis, without warranties or conditions of any kind.
