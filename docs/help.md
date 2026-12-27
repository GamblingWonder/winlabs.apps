<!-- layout: reference -->
# WinLabs guide

A WinLabs strategy is a small Lua script. It sets the next bet, WinLabs places it, and after every result your script decides
what to bet next. Write the script yourself on the Strategy page's **Programmer** tab, or make it without code on its **Builder** tab: the
builder turns rules like "after 2 losses, double the bet" into an ordinary Lua script that you can open and change.

This guide has three parts: [Using WinLabs](#the-window), a tour of the app page by page; [Lua scripts](#getting-started);
and the [Strategy builder](#strategy-builder).

Scripts written for the DiceBot program run unchanged: WinLabs uses the same names (`nextbet`, `chance`, `bethigh`, `dobet` ...).

> Gambling loses money over time: every bet has a house edge, and no strategy removes it. Try every script in the
> simulation first, and set the safety limits before betting real money.

- [The window](#the-window): the side bar, the status line, the run buttons, the headline numbers
- [A first run](#a-first-run)
- [The Casino page](#the-casino-page)
- [The Strategy page](#the-strategy-page): the Builder and Programmer tabs
- [The Simulate window](#the-simulate-window): a strategy tried offline, over up to 100 million bets or 1,000 runs
- [The Limits page](#the-limits-page)
- [The Session page](#the-session-page): the Overview, Dashboard and Stats tabs
- [The Chances tab](#the-chances-tab): what every win chance would have done
- [The Console tab](#the-console-tab): the log and the Lua console
- [The Settings page](#the-settings-page)
- [The Updates page](#the-updates-page)
- [Keyboard and mouse](#keyboard-and-mouse)
- [Where your data is kept](#where-your-data-is-kept)
- [Getting started](#getting-started) with Lua
- [Bet settings](#bet-settings): what you set
- [Session values](#session-values): what you read
- [Tables](#tables): `lastBet`, `site`
- [Callback](#callback): `dobet`
- [Functions](#functions)
- [Range Dice](#range-dice)
- [Limbo](#limbo)
- [Running scripts](#running-scripts): switching coin, the console, stopping, the sandbox
- [Tools](#tools): the editor, the offline harness, the samples
- [Strategy builder](#strategy-builder): what it is, quick start
- [The parts of a rule](#the-parts-of-a-rule)
- [The rules as a diagram](#the-rules-as-a-diagram)
- [How the rules run](#how-the-rules-run)
- [Conditions: the IF part](#conditions-the-if-part)
- [Actions: the THEN part](#actions-the-then-part)
- [Several conditions: AND and OR](#several-conditions-and-and-or)
- [Several actions](#several-actions)
- [Variables](#variables)
- [Examples](#examples)
- [Range Dice in the builder](#range-dice-in-the-builder)
- [Limbo in the builder](#limbo-in-the-builder)
- [Saving, loading and editing the Lua](#saving-loading-and-editing-the-lua)
- [Limits and good habits](#limits-and-good-habits)
- [Troubleshooting](#troubleshooting)

<!-- part: Using WinLabs -->

## The window

![The WinLabs window, on the Session page's Overview tab after a simulated run](images/app-session.png)

The window has four areas: the **side bar** on the left, the **headline numbers** along the top, the page you picked below
them, and the **status line** with the **run buttons** along the bottom. The numbers, the status line and the run buttons stay in
view whatever the page, so you can watch a run from anywhere.

### The side bar

The pages, in three groups: **Casino**, **Strategy** and **Limits** under *Betting*, **Session** under *Monitor*, and **Settings**
and **Updates** under *App*. **Updates** reads **Updates (new)** when a newer version is waiting. The Strategy page's **Builder**
tab and the Session page's **Stats** and **Chances** tabs can be hidden in [Settings](#pages).

The button with three lines at the top **minimizes the side bar** to its icons, to give the page more room; press it again to
bring the full side bar back. Minimized, it shows only the status dot and the run time at the bottom (point at them to read the
status). WinLabs remembers the choice.

At the bottom, **System status** shows:

| Line | What it shows |
|---|---|
| Status | **IDLE**, **RUNNING**, **PAUSING** (the bet in flight is being settled) or **PAUSED**; the dot is grey, blue or orange |
| Casino | the casino picked on the Casino page |
| Coin | the coin being bet. You can change it here even during a run: see [Changing coin during a run](#changing-coin-during-a-run) |
| Bet with | DuckDice only: **Main**, **Bonus** or **TLE** (see [Bet with](#bet-with-duckdice)). Fixed while a run is going |
| Run time | how long the bot has been betting; the clock stops while paused |
| Dark mode | switches between the dark and the light colours; the same setting as **Dark mode** in Settings |

### The status line

The line above the run buttons says what the next bet is and what happened last:

- **SIMULATION** or **LIVE**: fake money, or real money on the casino you picked.
- **Strategy**: the script a run uses, or the one running. *(edited, not saved)* after it means the editor holds changes that are
  not saved yet; a run uses them as they are.
- What the run is doing: *Running*, *Pausing after the current bet...*, *Paused*, *Stopping on the next win...* or *Stopping on the
  next loss...*. A run that paused by itself also says why and what to do.
- At the right, the last thing worth knowing: why the run ended, or, in red, why it did not start. Point at a line that is cut off
  to read all of it.

### The run buttons

| Button | What it does |
|---|---|
| **Start betting** | Starts the strategy named in the status line on the selected casino and coin (**F5**). See [Starting a run](#starting-a-run) for what it may ask first. |
| **Pause** / **Continue** | **Pause** holds the next bet; a bet already sent is settled first (the status reads *Pausing* until it is). **Continue** goes on with the same run, script values and totals. **F6** does the same. |
| **Stop** | Ends the run after the bet in flight (**Shift+F5**). |
| **Stop on win** / **Stop on loss** | End the run after the next winning or losing bet; a bet already sent counts. The button shows ✓ while armed; press it again to take it back. The last one pressed wins. |
| **Reset partial** | Sets [`partialprofit`](#partialprofit) back to 0. Works during a run. |
| **Reset stats** | Clears the totals, the bet list, the charts and the run time, after asking. The balance and the bet database are not touched. Only while no run is active. |
| **Help** | Opens this guide in its own window, at the section for the page you are on (also **F1**). |

In a narrow window the buttons take two lines.

**Totals carry on between runs.** Stop a run and start another, and the balance, profit, bets, charts and run time go on
from where they were, so several short runs read as one session. Press **Reset stats** to start the counts again.

A run can also **pause by itself**: when the next bet is larger than the balance, nothing is sent and the run waits. Add
funds, or lower `nextbet` in the [console](#the-console), then press **Continue**; the balance is read again from the
casino first.

### Starting a run

**Start betting** checks a few things before the first bet:

- **Which strategy.** If the Builder shows rules that are not the active strategy, WinLabs asks: **Save and start** saves them under
  the builder's name and runs them, **Start the active one** runs the script in the status line and leaves the rules in the builder.
- **The limits.** A box on the [Limits page](#the-limits-page) that is not right keeps the run from starting. The status line says
  which one.
- **Real money.** On a live casino it asks before the first bet, with the strategy, its first bet and your limits. It warns you when
  there is no stop-loss. **Cancel** has the focus, so pressing **Enter** by accident does not start the run.

The first bet is worked out by playing the script once offline. *depends on your balance* means the script bets a share of a balance
that WinLabs does not know yet: press **Refresh** on the Casino page to load it.

### The headline numbers

Seven cards along the top, refreshed several times a second during a run. Three of them have a chart as their background, faint
on the left, where the text is, and clearer towards the newest bets on the right:

| Card | Big number | Under it | Chart |
|---|---|---|---|
| **Balance** | the balance of the coin being bet | the coin | |
| **Session profit** | profit since the session began (since the last **Reset stats**) | *This session* | the session profit over the latest 80 bets: green above zero, red below |
| **Partial profit** | profit since the partial profit was last reset, by **Reset partial** or by the strategy ([`partialprofit`](#partialprofit)) | *Since last reset* | the partial profit over the latest bets, in the same colours; it drops to zero at every reset |
| **Wagered** | the total of every bet amount | *Bet size trend* | the size of the latest 80 bets |
| **Win rate** | wins as a percentage of bets | wins and losses | |
| **Bets** | bets placed | the run time | |
| **Losing streak** | the current losing streak | the longest one of the session | |

A number too wide for its card is shown smaller, never cut off.

### Pop out and Help

The Strategy page's **Builder** and **Programmer** tabs have a **Pop out** button that opens the tab in a window of its own, so you
can edit a script and watch the Session page side by side. The tab in the main window then says where it is and offers
**Show window** and **Put it back**; closing the extra window also puts the tab back. Closing WinLabs closes it too.

**Help** and **F1** open this guide in a Help window, at the section of the page you are on. In the script editor, F1 on a
name such as `nextbet` or `dobet` opens that name's entry. If the Help window cannot show the guide (it needs the Microsoft
Edge WebView2 runtime, which comes with Windows 11), it opens in your browser instead.

## A first run

On a new installation the Casino page has a short list, **First steps**: choose a strategy, try it offline, set your limits, start
betting. Each step has a button that takes you there and gets a tick once it is done; **Hide** closes the list. In more detail:

1. **Casino** page: pick **Simulation (offline)** and set the **Starting balance**. It bets fake money with the
   same maths as the real casinos.
2. **Strategy** page: on the **Programmer** tab, pick a sample script from the list, such as `martingale.lua`, or write your own.
   To make one without code, use the **Builder** tab and press **Save and use**. **Simulate...** shows at once what the strategy
   does over a million bets (see [The Simulate window](#the-simulate-window)).
3. **Limits** page: switch on at least **Stop after losing**, the stop-loss.
4. Press **Start betting**. Watch the headline numbers and the **Session** page, with its **Overview**,
   **Dashboard**, **Chances** and **Console** tabs.
5. **Pause** holds the next bet, **Stop** ends the run. The status line says why a run ended.
6. When the strategy behaves as you expect, pick a live casino on the **Casino** page, paste your API key, press
   **Refresh** to load your coins, pick a coin and start again. WinLabs shows what it is about to bet and asks before the first real bet.

## The Casino page

![The Casino page](images/app-casino.png)

Where the bets go, and with which coin. The page shows only the settings of the casino you picked: the starting balance for the
simulation, the connection for a live casino. The whole page is locked while a run is active.

### Casino and coin

**Casino** picks where to bet:

| Casino | Games | API key |
|---|---|---|
| Simulation (offline) | Dice, Range Dice, [Limbo](#limbo) | none: fake money, same maths as the real site |
| DuckDice | Dice, Range Dice | a Bot API key from your DuckDice account ([duckdice.io/bot-api](https://duckdice.io/bot-api)) |
| WolfBet | Dice | the API token from your WolfBet account (Settings, API) |
| SpinBazz | Dice (Speed Dice, in EUR or USD) | an API key from your SpinBazz profile page; support must switch the API on first ([spinbazz.com/dice-api](https://www.spinbazz.com/dice-api)) |
| Stake | Dice, [Limbo](#limbo) | the API token from your Stake account (Settings, Security). Stake sits behind a Cloudflare check: the first Refresh or Start opens a Stake window, which closes by itself once the check is passed (no login needed). Stake has no published bot API: WinLabs uses the site's own web API, so try a very small bet first |

Under the casino, **Games** lists the games WinLabs can bet there and the limits of each.

**Coin** lists the coins with their balances. Press **Refresh** to read them from the casino again (after entering the API
key, after a deposit, or after changing **Bet with**). The line under it says how the last refresh went.

**Starting balance**, shown with **Simulation (offline)**, is the fake balance a simulated run starts from.

### API key and site address

![The Casino page with a live casino](images/app-casino-live.png)

Shown under **Connection** when a live casino is picked.

- **API key / token**: paste the key from your casino account. It is hidden as you type. Without one, a live run does not
  start and the status line says so.
- **Connect / log in**: checks the key and loads your coins (the line under **Coin** says *Connected to ...*). For Stake it
  first opens Stake in a window, which stays open: pass the Cloudflare check there, log in if you want to copy your API
  token (Settings, Security), and press **Done**. The window
  is a browser with its own profile on this PC (`%LOCALAPPDATA%\WinLabs\WebView2`), so a login made there can stay in it, as in
  any browser. WinLabs itself bets with the API token, not with that login.
- **Disconnect**: forgets the account's coins and closes Stake's browser window. The API key is kept; press **Connect / log in**
  to use the casino again.
- **Remember the key**: ticked, the key is saved encrypted for your Windows user (DPAPI), so it is there next time. Unticked,
  it is kept only until you close WinLabs.
- **Site address / mirror**: leave it blank to use the casino's own address, or pick or type an official mirror. **Add to
  list** keeps the address you typed in the list, **Remove from list** takes it out. It must start with `https://`. Only use an
  address you trust: your API key is sent to it.

### Bet with (DuckDice)

With DuckDice selected, **Bet with** picks what your bets count towards. They always use your main balance. You can also set it in the side bar, under the coin.

| Bet with | What it does |
|---|---|
| Main balance | bets your main balance, nothing more |
| Wagering bonus | bets your main balance, with every bet counted towards the coin's active wagering bonus |
| Time Limited Event (TLE) | bets your main balance, with every bet entered in the active Time Limited Event |

In Bonus mode, WinLabs finds the coin's active wagering bonus; in TLE mode, your account's active TLE. Every bet carries
it, so DuckDice counts the bet towards that bonus or event. Neither has a balance of its own: the bets, the balance shown
and the "bet is more than the balance" check all use your main balance. If there is no active bonus for the coin, or no
active TLE, the run does not start and WinLabs says so. The mode cannot change during a run; a new mode applies from the
next run.

### Changing coin during a run

The coin in the side bar can change during a run (on the Casino page it is locked). The run switches before its next bet:
WinLabs reads the new coin's balance from the casino, and **bet amounts are not converted**, so a bet of 1 DOGE becomes a bet
of 1 ETH. On a live casino it asks first. The stop-loss and take-profit start counting again in the new coin. A script can
do the same by setting [`currency`](#currency).

## The Strategy page

Where you make the strategy a run uses. It has two tabs: **Builder**, for rules made without code, and **Programmer**, for
Lua scripts. Each tab has its own **Pop out** button and opens in its own window. **Simulate...**, at the right of the tabs, tries
the strategy of the tab you are on offline (see [The Simulate window](#the-simulate-window)). If you leave the Builder with changes that
are not saved yet, for the Programmer tab or for another page, WinLabs asks to save them first. **Not saved** marks either tab while it has such changes.

### The Builder tab

Makes a strategy out of **IF ... THEN ...** rules, without writing code. Set what to bet under **Start with**, press
**Add rule**, pick a condition and an action, and press **Save and use**: the builder writes them as a
script under the strategy's **Name** and selects it on the Programmer tab. Give each strategy a name of its own to keep several.

| Button | What it does |
|---|---|
| **Help** | Opens this guide at the [Strategy builder](#strategy-builder) part. |
| **Pick a prebuilt strategy to see what it does** and **Load** | The list at the top left. Picking one shows what it does; **Load** fills the builder with a [prebuilt strategy](#samples) for Dice, Range Dice or Limbo, after asking if there are rules. |
| **Pop out** | Opens the builder in its own window. |
| **Name** | The strategy's name, and the name of its script: *Night run* is saved as `Night run.lua`. A sample or a file brings its own name, with a number after it when you already have that script. |
| **Open file...** | Loads the rules from a strategy file (`.dbstrategy`) saved earlier. |
| **Save to file...** | Saves the rules as a strategy file wherever you choose, without making a script of them. |
| **Save and use** | Saves the rules as a script of that name in your scripts folder and selects it (**Ctrl+S**). It asks before it replaces another script of the same name. Only while no run is active. |
| **Clear rules** | Removes every rule after asking; **Start with** stays. Nothing is saved until **Save and use**. |
| **Diagram** / **List** | Above the rules: shows them as a [diagram](#the-rules-as-a-diagram), and goes back to the list. |
| **Collapse all** / **Expand all** | Next to **Diagram**: folds every rule while any is open, otherwise opens them all. A collapsed rule shows only its header with the one-line summary. Rules start collapsed when a script, file or sample is loaded; one made with **Add rule** starts open. |

A line in red says which rule has a value that is not allowed. Every part of a rule
is explained in the [Strategy builder](#strategy-builder) part of this guide, with worked examples.

### The Programmer tab

![The Programmer tab](images/app-strategy.png)

The script a run uses, in a Lua editor with colours, autocomplete and a syntax check.

- The **list** at the top picks a script from your scripts folder (`%APPDATA%\WinLabs\Scripts`). It is locked during a run.
- **Open...** opens a `.lua` file from anywhere; one from outside the scripts folder is copied into it (WinLabs asks before it
  replaces a different script of the same name).
- **Save script** saves your changes (**Ctrl+S**); **Save as...** saves under another name. If you pick another script or close WinLabs
  with changes that are not saved, WinLabs asks what to do with them.
- **Help** opens this guide at [Lua scripts](#getting-started); **Pop out** opens the editor in its own window.
- The line under the editor says whether the script parses; a problem is in red, and its line is marked in the editor.

The editor's keys (**Ctrl+S**, **Ctrl+Space**, **Ctrl+F**, **Ctrl+/**, **Alt+Shift+F**, **F1**) and the right-click menu are in
[The editor](#the-editor). What a script can set and read is in the [Lua scripts](#getting-started) part.

## The Simulate window

![The Simulate window after a simulation](images/app-simulate.png)

Plays a strategy offline at full speed, with fake money, to show what it does over many bets. Press **Simulate...** on the
[Strategy page](#the-strategy-page): it takes the rules of the **Builder** tab or the script of the **Programmer** tab, whichever
you are on, as they are now, saved or not. No real bets are placed and the Session page is not touched, so you can simulate while a
run is going.

Press **Start** to simulate and **Stop** to end it early. Every **Start** reads the strategy again, so change it, press **Start**
and compare. Closing the window stops the simulation; the settings stay until you close WinLabs.

### Simulation settings

| Setting | What it does |
|---|---|
| **Starting balance** | the fake balance; at first the **Starting balance** of the Casino page |
| **Number of bets** | how many bets to play, from 1 to 100,000,000; 1,000,000 at first |
| **Number of runs** | 1 shows one run in detail; more, up to 1,000, play the strategy again and again and compare the results: see [Many runs](#many-runs) |
| **Bet log** | for one run: keeps the bets so **Save bets** can write them to a file, up to the first 5,000,000. Off is faster |
| **Show chart** | draws the profit curve |
| **Latest bets in the chart** | how many bets the curve shows, from 1 to 100,000 |

The stop-loss, the take-profit and the largest single bet of the [Limits page](#the-limits-page) apply too; its maximum number of
bets and its delay do not. The games and their limits are those of the casino picked on the Casino page, so a strategy that would be
refused there is refused here.

### Reading the simulation

- The bar at the top shows how far it is, the balance, and the time running and left. When it ends, the line above the bar says
  why: all the bets played, a limit reached, `stop()`, an error in the script, or a bet larger than the balance. A real run pauses
  when the balance is too low; a simulation ends, because nobody can add funds.
- **Basic**, **More** and **Streaks** hold the numbers of the [Stats tab](#the-stats-tab), for this simulation. **Streaks** also
  shows how many streaks had each length; the last bar counts those of 12 or more.
- **Profit over bets** is the profit curve. **Freeze** holds it still while the simulation goes on, and **Reset** starts it again from the
  latest bet; the numbers stay.
- **Save bets** writes the bets to a CSV file: number, nonce, game, side, chance, roll, amount, profit, balance and result.
- What the script writes with `log()` or `print()` is not shown. To read it, run the script on the **Simulation (offline)** casino.

### Many runs

![The Simulate window after 1,000 runs](images/app-simulate-runs.png)

One simulation is one sequence of luck. Set **Number of runs** above 1 and WinLabs plays the strategy that many times, each run with
the same starting balance and new seeds, then shows how they compare:

- The sentence at the top: how many runs ended ahead, and how many **went broke**, which means the next bet was larger than what was
  left.
- **Profit of a run**: the best and the worst run, the middle one, a lucky and an unlucky one (1 run in 10 did better, or worse), and
  the average.
- **How the runs ended**: every bet played, a limit reached, `stop()`, or broke.
- **Runs by profit**: how many runs ended at each profit, the worst at the left and the best at the right.

In the picture, a martingale without a cap ends ahead in more than half of the runs, and still the average run loses: the runs that go
broke lose more than the others win. One simulation could easily have shown you a winner.

Many runs use half of the processor's cores, so a run that is betting meanwhile is not held up. **Stop** ends them early; only the
finished runs count. There is no bet log, chart or seeds for them.

### The seeds of a simulation

Every single simulation draws its rolls from new random seeds, shown at the left: a **server seed**, its hash, and a **client seed**. Each
roll comes from the HMAC-SHA512 of the client seed and the bet's nonce, keyed with the server seed, so the rolls can be checked
afterwards. This is WinLabs' own scheme, not the one of your casino: the seeds do not predict anything there.

> One simulation is one sequence of luck. Play [many runs](#many-runs) before you trust a result: a strategy that ends ahead once
> may lose everything the next time.

## The Limits page

![The Limits page](images/app-limits.png)

Safety limits that apply to every script. A run ends when one is reached, and the status line says which.

| Setting | Ends the run when |
|---|---|
| **Stop after losing** | the loss since this run started reaches this amount (the stop-loss) |
| **Stop after winning** | the profit since this run started reaches this amount (the take-profit) |
| **Stop after a number of bets** | this many bets have been placed in the run |
| **Never bet more than** | the next bet would be larger than this |
| **Delay between bets** | not a limit: the pause between bets, in milliseconds |

Each limit has a switch. Off, it does nothing, and the number stays in the box for the next time. On, it needs a number above 0: the
box says in red what is wrong, and a run does not start until it is right. Both `0.5` and `0,5` are half a coin.

A bet below 0 always stops the run, and a bet larger than the balance pauses it (see
[The run buttons](#the-run-buttons)). Limits are read when a run starts, so the page is locked during a run. Amounts are in
the coin being bet, shown next to each box. They count from the start of each run, even though the headline totals carry on from
earlier runs; after a coin switch, the stop-loss and take-profit count again from the switch.

## The Session page

What the current session did, on five tabs:

| Tab | What it shows |
|---|---|
| [Overview](#the-overview-tab) | the profit and bet size charts above the latest bets; or every chart, or the bets alone |
| [Dashboard](#the-dashboard-tab) | nine charts that you pick, move and resize |
| [Stats](#the-stats-tab) | every number of the session |
| [Chances](#the-chances-tab) | what every win chance would have done |
| [Console](#the-console-tab) | the log and the Lua console |

The **Stats** and **Chances** tabs can be hidden in [Settings](#pages).

### The Overview tab

![The Overview tab of the Session page](images/app-session.png)

The profit and bet size charts above the latest bets, so you can watch a run on one tab. **Show**, at the top right, picks what the
tab holds:

- **Charts and bets**: both. Drag the bar between them to give either more room.
- **All charts**: the [session charts](#the-session-charts), the combined one included.
- **Bets only**: the [bet list](#the-bet-list).

WinLabs remembers the choice.

### The session charts

![The Overview tab showing all charts](images/app-chart.png)

**All charts** gives the charts the whole tab and adds a third one:

- **Top**: the session profit after each bet. The line is green above your starting balance and red below it.
- **Middle**: the size of each bet, on the same bet axis, so you can see what a run of losses cost.
- **Bottom**: the **combined chart**, everything on one bet axis to see what happened together. The lines are the profit (with a
  filled green dot for a win and a hollow red one for a loss when there is room), the drawdown, the expected profit and the bet
  size, on the scale at the left. The bars behind them are the streaks, on the scale at the right: winning up, losing down.

Hover over a chart for the exact values of a bet. How many bets the charts show is set on the
[Settings](#the-settings-page) page (**Bets shown**; 0 shows all).

### The bet list

![The Overview tab showing the bets only](images/app-bets.png)

**Bets only** gives the list the whole tab. It holds the latest 300 bets, newest at the top: green for a win, red for a loss.

| Column | What it shows |
|---|---|
| # | the bet's number in the session |
| Time | when it settled |
| Game | Dice, Range Dice or Limbo |
| Side | High (over) or Low (under); for Range Dice, In or Out and the window, such as `In 2500-7499`; for Limbo, the target, such as `Limbo 2.00x` |
| Chance % | the win chance |
| Multiplier | what a win pays, the bet included |
| Roll | the number rolled; for Limbo, 99 divided by the multiplier drawn, so the bet won if this is not above the win chance |
| Nonce | the casino's number for the roll, to check it on the casino's site |
| Amount | the bet |
| Profit | what the bet won or lost |
| Result | Win or Loss |

Every bet, not just the latest 300, can be kept in the [bet database](#bet-database).

### The Dashboard tab

![The Dashboard tab of the Session page](images/app-dashboard.png)

Nine charts of the session on one tab. Hover over a chart for exact values, and over its title for what it shows.

| Chart | What it shows |
|---|---|
| **Profit** | the session profit after each bet: green above the start, red below |
| **Actual vs expected profit** | the session profit next to what the odds predicted for the same bets: the house edge on the amount wagered |
| **Bet size** | how much each bet put at risk |
| **Drawdown** | how far the profit is below its highest so far |
| **Rolling win rate** | the win rate over the latest 100 bets, next to the average chance of the same bets |
| **Streak timeline** | the streak each bet was part of: wins in a row go up, losses in a row go down |
| **Streak lengths** | how many finished streaks had each length: winning ones up, losing ones down |
| **Roll distribution (dice)** | how often each roll came up. **Exact rolls** draws a bar for each roll from 0.00 to 99.99; off, 200 bars of half a number each, which shows better how even the rolls are. Limbo is not counted |
| **Bet speed** | bets per second over the betting time, pauses left out |

The last three cover the whole session. The others show the latest bets, as many as **Bets shown** in
[Settings](#appearance-charts-and-sounds) says.

**To arrange the charts**, press **Customize**:

- Tick the charts you want in the list at the top; the **X** on a chart also takes it off.
- Drag a chart to move it, or its bottom right corner to change its size. The others make room and close the gaps.
- **Reset layout** brings all nine back in their first places and sizes.
- Press **Done** to finish. The layout is saved as you go.

**To keep several layouts**, type a name under **Save this layout as** and press **Save setup** (**Replace setup** when the name is
taken). Pick one in the **Setup** list, which you can use without **Customize** too. **Default** is the first layout. **Unsaved
layout** holds changes you have not saved under a name, so you can look at another setup and come back. **Delete setup** deletes the
setup of that name; the charts on screen stay as they are.

### The Stats tab

![The Stats tab of the Session page](images/app-stats.png)

Every number of the session, in the manner of DiceBot's stats panel. Like the
[headline numbers](#the-headline-numbers), it counts from the last **Reset stats** and refreshes during a run. Green with `+`
or ▲ is good news, red with `-` or ▼ bad. Hover over a name to see what it means.

At the top, an overview:

- Four cards: **Luck**, **Return on wagered**, **Largest drawdown** and **Bets per second**. The first two turn green when they are
  good news and red when they are bad.
- **Win rate**: the inner ring is the share of bets won, the outer one the share the odds predicted.
- **Streaks**: the current streak, and small charts of how many winning and losing streaks ended after 1, 2, 3 ... bets (the last
  bar is 12 or more) above the longest of each.
- **Session profit**: the profit line of the session, with its highest, its lowest and the profit per bet.
- **Bets by game**: how many bets were High, Low, Range Dice and Limbo.

Below it, every number in groups:

| Group | Numbers |
|---|---|
| **Profit** | profit; the highest and lowest the profit reached; the largest drawdown (the largest fall from an earlier high); profit per bet; return on wagered (profit as a percentage of the amount wagered); the highest and lowest balance |
| **Bets and luck** | bets, wins, losses, win rate; the expected win rate (the average chance bet) and expected wins (the sum of every bet's chance); **Luck**, wins against expected wins: 100% is exactly what the odds predicted, above it luckier |
| **Streaks** | the current streak; the longest and the average winning and losing streaks |
| **Bet sizes** | wagered; the average, largest and smallest bet; the most one bet won and lost |
| **Rolls** | how many bets were High, Low, Range Dice and Limbo; the average roll (fair rolls average about 49.99) |
| **Speed** | bets per second; profit and wagered per hour, from the run time |

The groups fill the width of the tab: a wider window puts more of them side by side, a narrower one fewer.

## The Chances tab

![The Chances tab of the Session page after a simulated run](images/app-chances.png)

The Session page's **Chances** tab. Every roll of the run, checked against a ladder of win chances: for each chance, what betting **High** (roll over) and
**Low** (roll under) would have won, whatever your script actually bet. Use it to see how long a chance can go without a win
before you build a strategy on it.

### The chance list

- **Chances**: the win chances to follow, in percent, separated by commas (0.01 to 98, a point for decimals). Leave it blank,
  or press **Default list**, for the default ladder. A mistake is shown in red under the box. Chances your script bets at are
  added by themselves. A new list is used from the next run.
- **Rolls shown**: how many of the latest rolls the strip shows. Changing it keeps the counts.
- **Track chances**: untick it to save work on very fast runs; ticked again, it counts from the next roll. Builder strategies
  that use the [Chance conditions](#chance-rolls-since-win) keep their own counts either way. Hiding the tab in
  [Settings](#pages) stops the counting too.

### Reading the ladder

Each row is a chance, lowest first. High wins when the roll is in the top *chance*% of 0-99.99, Low when it is in the bottom
*chance*%.

| Column | What it shows |
|---|---|
| Strip | the latest rolls, newest on the right. A block in the top lane is a roll High would have won, in the bottom lane one Low would have won; gaps are misses |
| Since | rolls since that side last won |
| Worst | the longest run of rolls without a win |
| Avg | the average run without a win; a chance of *p*% averages about 100/*p* |

A blue dot marks the chance of the latest bet. In a narrow window the less important columns are hidden. Scroll with the
mouse wheel when the ladder is long.

### The bets of one chance

Click a chance to see the latest bets against it: the roll, whether High and Low would have won, your own bet, its result
and profit. The line at the top compares how often each side won with what the odds predict, and counts your bets at that
chance. Bets at that chance are in bold; **Only my bets at this chance** hides the others. The list is a snapshot of the
newest 300 bets: during a run, press **Refresh** to read them again. Close it with ✕, **Esc** or a click outside.

![The bets of one chance](images/app-chance-details.png)

## The Console tab

![The Console tab of the Session page](images/app-log.png)

The Session page's **Console** tab. What the bot did, newest line at the bottom: when a run started and on what, coin switches, your script's `log()` and
`print()` output, errors, and why a run ended (see [When a run stops](#when-a-run-stops)). The view follows new lines; scroll up
to read and it stays put, scroll back to the bottom to follow again. The latest 3000 lines are kept.

To copy lines, select them (click, **Shift**+click or **Ctrl**+click for several, **Ctrl+A** for all) and press **Ctrl+C**, or
right-click for **Copy**, **Copy all** and **Select all**. Lines are copied in the order they appear, one per line.

The box at the bottom is the **Lua console**: during a run, a line typed there runs inside the script before its next bet (at
once while paused). Set a value (`nextbet = 0.0001`), call a function (`stop()`), or type an expression (`balance`) to see its
value. **Enter** or **Run** runs it; **Up** and **Down** go through earlier lines. See [The console](#the-console).

## The Settings page

![The Settings page](images/app-settings.png)

Laid out like the settings of VS Code: a search box at the top, the categories on the left and the settings on the right.

- **Search settings**: type words to show only the settings that have all of them (in the name, the description or the
  category). The categories list counts what each one has left. **Esc** clears the search.
- **Categories**: a click jumps to that category; scrolling the settings moves the selection with them.
- A **bar on the left** of a setting means it is not at its default. Point at it to show its **reset** button, which puts
  that one setting back.

### Appearance, charts and sounds

- **Dark mode**: dark colours; off, light ones. It applies at once, to every window and to this guide. The **Dark mode** switch in
  System status is the same setting.
- **Size**: how large text, buttons and charts are in every window, from 90% to 150%.
- **Bets shown**: how many of the latest bets the charts of the Session page show; 0 shows all.
- **Script sounds**: whether [`ching()`](#ching) and [`alarm()`](#alarm) make a sound.

### Pages

Switch off the tabs you do not use; they go at once, and the choice is kept. All three are on by default.

- **Builder**: the [Builder tab](#the-builder-tab) of the Strategy page; hidden, the page shows only Programmer. Scripts
  made with it still run when it is hidden, and changes not saved yet are still there when it comes back. A builder popped
  out in its own window closes.
- **Chances**: the [Chances tab](#the-chances-tab) of the Session page. Hidden, rolls are not counted against the ladder, which spares the
  work on fast runs; shown again, it counts from the next roll.
- **Session stats**: the [Stats tab](#the-stats-tab) of the Session page. Its numbers are still counted while it is
  hidden, so they are right when it comes back.

### Your data

Shows the data folder (`%APPDATA%\WinLabs`). **Open data folder** and **Open scripts folder** open them in Explorer. Your
scripts and settings stay there when WinLabs updates.

### Bet database

- **Save every bet to the database**: keeps every settled bet in a SQLite file (`bets.db` in the data folder by default).
- **Change location...** picks another file. Picking an existing file adds to it; the old file is not moved.
  **Use default** goes back to `bets.db`; **Open folder** opens the folder that holds it.
- Only while no run is active. Avoid the WinLabs install folder: updates replace it.

### Remote control

Lets **WinLabs Dashboard** watch this WinLabs and start, pause, stop and set it up, from this PC or another one. The
dashboard can also read the coins of your casino account and open, edit and save your scripts. A script saved from the
dashboard replaces the one on the **Strategy** page when it is the selected script; a run in progress keeps the code it
started with.

- **Who can connect**: **Off** (the default), **This PC only**, or **This PC and the network**. For the network, allow WinLabs
  when Windows Firewall asks.
- **Port**: 1024 to 65535; press **Tab** to apply. The line under it says whether WinLabs is listening.
- **Copy connection line** copies the line to paste in the Dashboard's **Add bot**.
- **New token** makes a new password: every dashboard that has the old line is locked out.

The connection is encrypted and the dashboard checks it is talking to this WinLabs. **The connection line holds the
password**: anyone with it can bet with your account and change your scripts, so keep it private. A run started from a dashboard does not ask the
live-betting question here; the dashboard asks it. Changes to a script that are not saved here are kept as a copy, such as
`martingale (unsaved).lua`, before a dashboard replaces the script. Every command received (not the status reads) is written to the Console tab with the address it
came from.

### Updates

**Check on start**: the same switch as **Check for updates when the app starts** on the [Updates page](#the-updates-page).

### Reset to defaults

**Reset limits and preferences** puts the safety limits, the delay, sounds, chart size and simulation balance back to their
defaults, after asking. This switches your stop-loss off too. Your API key, update token, casino and scripts are kept. Only while no run is active.

## The Updates page

Shows the version you have. **Check for updates when the app starts** checks at every start (the side bar then shows
**Updates (new)** when there is one). **Check now** checks at once; **Download and install** downloads the new version, closes
WinLabs, updates it and starts it again, after asking. Stop any run first. The release notes of the new version are shown
underneath.

An update replaces the install folder only: your scripts, settings and bets are in the data folder and are kept.

## Keyboard and mouse

| Where | Key | What it does |
|---|---|---|
| Anywhere | **F1** | this guide, at the section for the page |
| Anywhere | **F5** | start betting |
| Anywhere | **F6** | pause, or continue |
| Anywhere | **Shift+F5** | stop |
| Anywhere | **Esc** | closes the bets of one chance |
| Builder | **Ctrl+S** | save and use |
| Script editor | **Ctrl+S** | save the script |
| Script editor | **Ctrl+Space** | complete a name |
| Script editor | **Ctrl+F** | find |
| Script editor | **Ctrl+/** | comment or uncomment the selected lines |
| Script editor | **Alt+Shift+F** | beautify (re-indent) the script |
| Script editor | **F1** | help for the name at the cursor |
| Script editor | right-click | undo, redo, cut, copy, paste, find, complete, comment, beautify, help |
| Lua console | **Enter** | run the line |
| Lua console | **Up** / **Down** | earlier and later lines |
| Console log | **Ctrl+A** / **Ctrl+C** | select all lines / copy the selected lines |
| Console log | right-click | copy, copy all, select all |
| Chances tab | click a chance | its bets |

Closing WinLabs asks first when a run is active, or when a script or the builder has changes that are not saved. It then stops the
run after the bet in flight and saves your settings. When Windows signs out or shuts down, nothing is asked: changes to a script are
kept as a copy, such as `martingale (unsaved).lua`, but **unsaved rules in the builder are lost**.

## Where your data is kept

Everything WinLabs keeps is in `%APPDATA%\WinLabs` (**Settings**, **Open data folder**). The install folder is replaced on
every update, so nothing of yours is kept there.

| What | Where |
|---|---|
| Settings, and your dashboard setups | `settings.json`, with the API key encrypted when remembered, and the remote control's token and certificate always encrypted |
| Your scripts | `Scripts\` |
| Every settled bet | `bets.db` (SQLite), unless you moved it or turned it off on the Settings page |
| Unexpected errors | `Logs\errors.log`, with the full details (no API key or token); about 1 MB, plus `errors.old.log` |

<!-- part: Lua scripts -->

## Getting started

### A first script

A martingale: double the bet after a loss, go back to the starting bet after a win, and give up after 8 losses in a row.

```lua
basebet    = 0.0001   -- your own variable: the starting bet
chance     = 49.5     -- win chance in percent
bethigh    = true     -- roll high
maxlosses  = 8

nextbet = basebet     -- the first bet

function dobet()      -- runs after every bet
  if win then
    nextbet = basebet
  elseif losestreak >= maxlosses then
    log("Hit " .. maxlosses .. " losses in a row, stopping.")
    stop()
  else
    nextbet = nextbet * 2
  end
end
```

Pick **Simulation (offline)** on the **Casino** page and press **Start betting** to watch it run with fake money. Always try a
new script in the simulator first.

### How a script runs

1. **When the run starts**, the script's top-level code runs once: everything outside `function dobet()`. This is where you
   set the first bet and your own variables. `balance`, `currency` and `site` are already filled in.
2. WinLabs **reads the next bet** from [`nextbet`](#nextbet), [`chance`](#chance) and [`bethigh`](#bethigh) (or the
   [Range Dice](#range-dice) values, or for [Limbo](#limbo) `nextbet` and `chance` alone), checks it and sends it to the casino.
3. When the result comes back, WinLabs **updates** the [session values](#session-values) and [`lastBet`](#lastbet), then
   **calls [`dobet()`](#dobet)**.
4. Back to step 2, until something [stops the run](#when-a-run-stops).

Good to know:

- `dobet()` runs **after** every bet, never before the first one, so the first bet is whatever the top-level code set.
- Variables keep their values between bets: Lua globals live for the whole run. Use them for counters and state.
- Anything `dobet()` does not change stays as it was. A script that only sets `nextbet` keeps its chance and side.
- **Pause** waits for the bet in flight and its `dobet()`; **Continue** carries on with the script exactly as it was.
- When `nextbet` is more than the balance, the run **pauses** instead of stopping: nothing is sent and the totals and
  script are kept. Add funds or lower `nextbet` in the [console](#the-console), then press **Continue**; the balance is
  read again from the casino before the bet is checked again.

## Bet settings

Set these in the top-level code for the first bet and in `dobet()` for the ones after it. WinLabs reads them just before each bet.

### nextbet

> **Variable** · number · you set · starts at `0`

The amount of the next bet, rounded to 8 decimals. The run [stops](#when-a-run-stops) before a bet below 0 or above **Largest
single bet allowed**, and when the script never sets `nextbet`. A bet above the balance pauses it. A bet of exactly 0 is sent as it
is; whether it is accepted is up to the casino.

```lua
nextbet = nextbet * 2     -- double it
```

### chance

> **Variable** · number · you set · starts at `49.5`

Original Dice: the win chance in percent, 0.01 to 98, rounded to 2 decimals. A value outside that range is moved to the nearest
end; it does not stop the run. Ignored while [`game`](#game) is `"range"`.

[Limbo](#limbo): sets the target multiplier, which is 99 / `chance`. Here it can go from 0.0001 to 98 and is not rounded.

### bethigh

> **Variable** · boolean · you set · starts at `true`

Original Dice: `true` bets High (over), `false` bets Low (under). High wins when the roll lands in the top *chance*% of 0 to
99.99, Low when it lands in the bottom *chance*%: at 49.5% a High bet wins on 50.50 or more. Ignored for [Limbo](#limbo), which has no
side.

```lua
bethigh = not bethigh     -- switch sides
```

### game

> **Variable** · string · you set · starts at `"dice"`

Which game the next bet uses: `"dice"` (Original Dice), `"range"` ([Range Dice](#range-dice)) or `"limbo"` ([Limbo](#limbo)). It
is read for every bet, so a script can mix the games its casino has. Any other value stops the run.

### currency

> **Variable** · string · you set or read · starts at the coin chosen on the Casino page

The coin being bet, for example `"DOGE"`. Set it to another coin's symbol (letters and digits, up to 16; case does not matter)
to [switch coin](#switching-coin) before the next bet.

## Session values

WinLabs updates these after every bet, before it calls `dobet()`. Setting them changes nothing.

### balance

> **Variable** · number · read only · starts at the casino's balance

The current balance of the coin being bet. On DuckDice it is your main balance, whatever
[**Bet with**](#bet-with-duckdice) says.

### win

> **Variable** · boolean · read only · starts at `false`

`true` if the last bet won.

### profit

> **Variable** · number · read only · starts at `0`

Session profit, negative when behind. `currentprofit` is the same value, for DiceBot scripts.

```lua
if profit >= 0.01 then stop() end     -- take-profit inside the script
```

### partialprofit

> **Variable** · number · read only · starts at `0`

Profit since the last [`resetpartialprofit()`](#resetpartialprofit). Useful for "win this much, then start a new cycle".

### previousbet

> **Variable** · number · read only · starts at `0`

The amount of the last bet.

### wagered

> **Variable** · number · read only · starts at `0`

The total amount bet this session.

### bets

> **Variable** · integer · read only · starts at `0`

The number of bets placed this session.

### wins

> **Variable** · integer · read only · starts at `0`

The number of bets won this session (not in a row; see [`winstreak`](#winstreak)).

### losses

> **Variable** · integer · read only · starts at `0`

The number of bets lost this session (not in a row; see [`losestreak`](#losestreak)).

### winstreak

> **Variable** · integer · read only · starts at `0`

Wins in a row, counting the last bet. 0 after a loss.

### losestreak

> **Variable** · integer · read only · starts at `0`

Losses in a row, counting the last bet. 0 after a win.

```lua
if losestreak % 3 == 0 then chance = chance + 5 end
```

## Tables

### lastBet

> **Table** · read only · after the first bet

The details of the bet that just settled. `lastbet` holds the same data with lower-case keys (`lastbet.roll`, `lastbet.win`
...), so use whichever your script already uses. It does not exist until the first result, so reading it in the top-level code
is an error.

| Key | Type | Meaning |
|---|---|---|
| `Roll` | number | The roll on the 0 to 99.99 scale. Limbo: the multiplier drawn, the same as `Result`. |
| `Number` | integer | The raw roll, 0 to 9999 (`Roll` times 100). Range Dice uses this scale. Limbo: 9900 divided by the multiplier drawn. |
| `Chance` | number | The win chance of the bet, in percent. |
| `Amount` | number | The amount bet. |
| `Profit` | number | What the bet won or lost (negative on a loss). |
| `Win` | boolean | `true` if it won. |
| `High` | boolean | Original Dice: `true` if it was a High bet. Always `false` for Limbo. |
| `Payout` | number | The payout multiplier reported by the casino. |
| `Hash` | string | The bet's hash from the casino. |
| `Nonce` | number or nil | The casino's bet nonce (`nil` when it does not report one; the simulator counts from 1). |
| `Game` | string | `"dice"`, `"range"` or `"limbo"`. |
| `RangeLow`, `RangeHigh` | integer | Range Dice: the bounds of the bet. |
| `RangeIn` | boolean | Range Dice: `true` if it bet inside the range. |
| `Target` | number | Limbo: the target multiplier of the bet. 0 for the dice games. |
| `Result` | number | Limbo: the multiplier drawn. 0 for the dice games. |

```lua
-- would a High bet at the current chance have won?
if lastBet.Roll >= site.MaxRoll - chance then log("high would have won") end
```

### site

> **Table** · read only

The casino being played.

| Key | Type | Meaning |
|---|---|---|
| `Name` | string | The casino's name. |
| `edge` | number | The house edge in percent (1 on DuckDice). |
| `MaxRoll` | number | The top of the roll scale: 100. |
| `MaxRangeNumber` | integer | The highest raw roll: 9999. |

## Callback

### dobet

> **Callback** · you define it · runs after every bet

```lua
function dobet()
  -- look at win, profit, lastBet ... and set nextbet, chance, bethigh
end
```

WinLabs calls it after every settled bet, once the [session values](#session-values) and [`lastBet`](#lastbet) are up to date.
A script without one bets the same thing every time. One call may use up to 20 million Lua instructions; more than that stops the
run as an endless loop (normal scripts use a few thousand).

## Functions

### log

> **Function** · returns nothing

```lua
log(value)
```

Writes one value to the **Console** tab, where the newest line is at the bottom, next to the console. The tab follows new lines
unless you have scrolled up to read. It batches output and keeps the newest 3,000 lines, so logging on every bet is fine.

### print

> **Function** · returns nothing

```lua
print(...)
```

Like `log`, but takes several values, separated by tabs. Text with line breaks becomes several lines.

### stop

> **Function** · returns nothing

```lua
stop()
```

Ends the run once `dobet()` returns: no further bet is placed. Code after `stop()` in the same call still runs, so follow it with
`return` if that matters.

### resetpartialprofit

> **Function** · returns nothing

```lua
resetpartialprofit()
```

Sets [`partialprofit`](#partialprofit) back to 0 and starts counting again from the next bet.

### resetseed

> **Function** · returns nothing

```lua
resetseed([clientseed])
```

Changes the provably fair seeds of your casino account just before the next bet. Without a client seed it uses a random one. The
casino starts its nonce again, and the Console tab shows the new client seed and the hash of the new server seed.

Only **Stake** can do this from WinLabs. On the other casinos and in the simulator the call is ignored and the log says so once. If
the casino refuses the change, the log says why and the run goes on with the seeds it has.

```lua
if bets % 1000 == 0 then resetseed() end     -- new seeds every 1000 bets
resetseed("my own seed")                     -- with a client seed of your choice
```

New seeds do not change the odds: every roll is as likely as before.

### ching

> **Function** · returns nothing

```lua
ching()
```

Plays the "win" sound. Turn off **Script sounds** on the **Settings** page to mute it.

### alarm

> **Function** · returns nothing

```lua
alarm()
```

Plays the alarm sound. Muted with the same option as `ching()`.

### rangechance

> **Function** · returns number

```lua
rangechance(low, high [, inside])
```

The win chance of a Range Dice window, in percent. `inside` defaults to `true`. Bounds outside the [range rules](#range-rules)
are an error.

```lua
rangechance(2525, 7474)          --> 49.5
rangechance(0, 999, false)       --> 90
```

### setrange

> **Function** · returns number

```lua
setrange(chance [, inside [, center]])
```

Sets up a Range Dice bet for a win chance: it sets [`game`](#game) to `"range"` and fills in [`rangelow`](#rangelow),
[`rangehigh`](#rangehigh) and [`rangein`](#rangein). `chance` is clamped to 0.01-98, `inside` defaults to `true`, and `center`
(0-9999, default 5000) is where the window sits; it is moved just enough to stay inside 0-9999. Returns the chance actually used.

```lua
setrange(33)              -- 33% inside a window centred on 5000
setrange(80, false)       -- 80%, winning outside the window
setrange(10, true, 1000)  -- 10% inside, centred near 1000
```

## Range Dice

Range Dice bets on a window of the raw 0 to 9999 roll instead of over or under. Set [`game`](#game) to `"range"` to use it for
the next bet; `chance` and `bethigh` are then ignored. [`setrange()`](#setrange) is the easy way to set all of this. WolfBet,
SpinBazz and Stake have no Range Dice; a script that uses it there stops with a message.

### rangelow

> **Variable** · integer · you set · starts at `0`

The lower bound of the window, 0 to 9999, included.

### rangehigh

> **Variable** · integer · you set · starts at `4999`

The upper bound of the window, 0 to 9999, included.

### rangein

> **Variable** · boolean · you set · starts at `true`

`true` wins when the roll lands inside the window, `false` when it lands outside.

### Range rules

The win chance is the numbers the bet covers divided by 100, in percent: inside 2525 to 7474 covers 4,950 numbers and wins 49.5%.
Before each Range Dice bet WinLabs checks that

- `0 <= rangelow <= rangehigh <= 9999`, and
- the win chance is between 0.01% and 98% (above 98% the 1% house edge would push the payout below 1x).

If not, the run stops with a message saying which.

## Limbo

In Limbo you pick a **target multiplier** and the game draws a multiplier of 1.00x or more. The bet wins when the multiplier drawn
reaches the target, and a win pays the target: 0.001 on a 2.00x target returns 0.002. There is no High or Low.

Stake and the simulator have Limbo; a script that uses it on another casino stops with a message.

### Target and win chance

WinLabs sets the target through the win chance, as for Dice, so the same strategy can play both games:

> **target = 99 / chance**, rounded down to two decimals

| Win chance % | Target |
|---|---|
| 49.5 | 2.00x |
| 10 | 9.90x |
| 9.9 | 10.00x |
| 5 | 19.80x |
| 0.099 | 1000.00x |

To bet a target you have in mind, turn it around: chance = 99 / target. The 99 instead of 100 is the 1% house edge, the same as
for Dice. Targets go from 1.01x to 1,000,000x. Because the target is rounded, the chance shown for a bet can differ a little
from the one you set: it is the chance of the target that was bet.

### Limbo in a script

Set [`game`](#game) to `"limbo"` and [`chance`](#chance) to 99 / target. [`bethigh`](#bethigh) and the Range Dice values are
ignored. After the bet, `lastBet.Target` is the target and `lastBet.Result` the multiplier drawn.

```lua
game    = "limbo"
target  = 10
chance  = 99 / target
nextbet = 0.0001

function dobet()
  log("drew " .. lastBet.Result .. "x, needed " .. lastBet.Target .. "x")
end
```

The samples `limbo_martingale.lua` and `dice_limbo_switch.lua` are complete [scripts](#sample-scripts) to start from.

### Limbo on the other pages

The [Chances tab](#the-chances-tab) counts Limbo results too. It turns the multiplier drawn into a roll, 99 / multiplier, so a
high multiplier is a low roll and a Limbo win counts as a Low win at its chance. The [bet list](#the-bet-list) shows that roll.

## Running scripts

### Switching coin

Set [`currency`](#currency) to another coin's symbol and the next bet uses that coin:

```lua
if profit >= 1 then currency = "ETH" end
```

Before that bet WinLabs reads the new coin's balance from the casino and updates `balance`. **Bet amounts are not converted**:
a bet of 1 stays a bet of 1 in the new coin, so set `nextbet` too. The stop-loss and take-profit start counting again from the
switch.

### The console

While a run is active, the line at the bottom of the **Console** tab runs Lua **inside the running script**: it sees and changes
the same globals as `dobet()`. Type a line and press Enter; Up and Down go through earlier lines.

```lua
nextbet = 0.0001            -- the next bet is 0.0001
chance = 10; bethigh = false
balance                     -- an expression shows its value: = 99.5
resetpartialprofit()
function dobet() nextbet = previousbet * 2 end   -- replace the strategy from the next result on
stop()                      -- end the run
```

- A line runs **between bets**: before the next bet, never while one is being settled. While the run is
  paused it runs at once, so you can pause, change values and press **Continue**.
- The log shows the line after `>`, its value after `=`, and `print()` output as usual. An error is shown as
  **Console error** and does not stop the run.
- The console has the same [sandbox](#the-sandbox) and the same 20 million instruction limit per line as the script.
- `dobet()` runs after every result and may set the same values again: `nextbet = 1` lasts one bet if `dobet()` sets `nextbet`.
  To change a strategy for good, change the variable it reads (`basebet = 1`) or redefine `dobet`.
- Changes last until the run ends. They are not saved to the script file.

### When a run stops

A run ends when you press **Stop**, or when one of these happens. The [status line](#the-status-line) and the Console tab say why.

| Reason | When |
|---|---|
| You pressed **Stop on win** or **Stop on loss** | After the next winning or losing bet and its `dobet()`. A bet already sent when you press it counts. Press the button again to take it back. |
| The script called `stop()` | After the `dobet()` that called it. |
| You called `stop()` in the [console](#the-console) | Before the next bet, or at once while paused. |
| `nextbet` is below 0, or the script never sets it | Before the bet. A bet of exactly 0 is sent. |
| `nextbet` is above **Never bet more than** | Before the bet. |
| Stop-loss, take-profit or maximum bets reached | After a bet. These are set on the [**Limits** page](#the-limits-page) and apply to every script. |
| A bad value | `nextbet` or `chance` is not a number, `game` is not `"dice"`, `"range"` or `"limbo"`, a Range Dice window breaks the [range rules](#range-rules), or `currency` is not a coin symbol. |
| A Lua error | A mistake while the script runs, such as calling a function that does not exist or reading `lastBet` before the first bet. The message gives the line. |
| An endless loop | One run of the top-level code or of `dobet()` used more than 20 million Lua instructions (`while true do end`). |
| A casino error | The casino refused a bet or could not be reached. |

A bet that has been sent is always settled before the run ends, so no result is lost.

### The sandbox

Scripts run in [MoonSharp](https://www.moonsharp.org), a Lua interpreter with **Lua 5.2** syntax, inside a sandbox:

- **Available**: `math`, `string`, `table`, `bit32`, coroutines, metatables, `pcall` and `error`, `print`, `tostring`,
  `tonumber`, `type`, `pairs`, `ipairs`, `select`, `assert`, and `os.time`, `os.clock` and `os.date`.
- **Not available**: files (`io`), running programs or other `os` functions, loading code (`require`, `load`, `dofile`), and the
  network. A script can only read results and set the next bet.
- Numbers are ordinary Lua numbers (double precision). WinLabs rounds `nextbet` to 8 decimals when it reads it, so tiny
  differences from multiplying do not matter.
- `math.random` is not tied to the dice: the casino decides every roll, so a script can use it freely for its own choices.

## Tools

### The editor

The Strategy page's **Programmer** tab edits the scripts in your scripts folder (`%APPDATA%\WinLabs\Scripts`, which updates never touch).

- **Autocomplete**: type two letters or a `.`, or press **Ctrl+Space**; **Tab** or **Enter** accepts. It knows every name on this
  page, with a short description of each.
- **Help**: press **F1** with the cursor on a name such as `nextbet` or `dobet` to open its entry in this guide (also on the
  right-click menu). Anywhere else on the page, **F1** or the **Help** button opens the guide at [Lua scripts](#getting-started).
- **Syntax check**: 400 ms after you stop typing, a line under the editor says whether the script parses, and the line with the
  problem is marked. Mistakes that only show up while the script runs are reported on the Console tab.
- **Open...** opens a `.lua` file from anywhere (one from outside the scripts folder is copied into it), **Save script** saves,
  and **Save as...** saves under a new name.
- The [Strategy builder](#strategy-builder) writes a script with the name you give the strategy. Its own variables are called `var_<name>` in the Lua, and saving the
  builder again overwrites the file, so save hand-edited copies under another name.

### Offline harness

`tools/lua-harness/run.lua` runs a script on any plain Lua 5.2 or newer, without WinLabs:

```
lua tools/lua-harness/run.lua src/WinLabs.Desktop/Scripts/martingale.lua 300 1 1000 -v
```

The arguments are the script, the number of bets, a random seed, the starting balance and `-v` to print `log()` output. It
applies the same rules as WinLabs (the 0.01-98% chance window, Range Dice bounds, 8-decimal bets, `partialprofit`, `stop()`) and
prints one summary line. It does not play Limbo: test Limbo scripts with
the simulator in WinLabs. It is not MoonSharp, so it will not catch differences that are specific to MoonSharp.

### Sample scripts

WinLabs copies these into your scripts folder at every start, unless a file of that name is already there. Delete one to get the
shipped version back.

| Script | What it does |
|---|---|
| `martingale.lua` | Doubles after a loss, back to the base bet after a win; stops after 8 losses in a row. |
| `dalembert.lua` | Adds one unit after a loss, removes one after a win (never below the base bet). |
| `flat_with_target.lua` | The same bet every time until a profit target; a baseline to compare other strategies with. |
| `progressive.lua` | Starts at a 90% chance and 1/100,000 of the balance (at least 0.00001). Each win lowers the chance by up to 5%, never below 10%; each loss raises the bet by up to 5%, to at most 3 times the base bet. Starts over once the partial profit is above 0. It does not stop by itself: its stop-loss, take-profit and maximum-bet stops are switched off at the top of the script. |
| `range_*.lua` | Nine Range Dice strategies with a fixed or changing chance (a martingale, a sliding window, a chance ladder, a sine wave ...). |
| `limbo_martingale.lua` | [Limbo](#limbo) at a 2x target; doubles after a loss, back to the base bet after a win, stops after 8 losses in a row. |
| `dice_limbo_switch.lua` | A martingale on Dice that, after 6 losses in a row, bets on Limbo at 10x until it hits, then goes back to Dice; stops after 20 Limbo misses in a row. |

Every bet has a negative expected value (about 1% house edge). A betting system changes how wins and losses are spread out,
not the expectation.

<!-- part: Strategy builder (no code) -->

## Strategy builder

The Strategy page's **Builder** tab makes a betting strategy out of rules, without writing code. Each rule reads like a sentence:

> **IF** *(something happens)* **THEN** *(do something)*

When you press **Save and use**, WinLabs turns the rules into a normal Lua script and selects it on the **Programmer** tab, so
you can read it, change it by hand, and run it exactly like any other script. To write Lua yourself, see [Lua scripts](#getting-started) above.

![The Builder tab](images/builder-window.png)

### Quick start

1. Open the **Strategy** page's **Builder** tab. To start from a ready-made strategy instead of an empty page, pick one in the list at
   the top left and press **Load** (see [Samples](#samples)); then change it as you like.
2. Under **Start with**, pick the **Game**, then set the **Bet amount**, the **Win chance %** and the **Side**: High (roll over) or
   Low (roll under) for Dice, Inside or Outside for Range Dice, plus the **Range centre** (see
   [Range Dice in the builder](#range-dice-in-the-builder)). Limbo has no side: the box shows the **Target** of the chance instead
   (see [Limbo in the builder](#limbo-in-the-builder)). These are what the strategy bets before any rule changes them. **Min bet** and **Max bet** (0 = none) keep every bet the rules set
   within limits: after each bet a smaller bet is raised to the minimum and a larger one lowered to the maximum. Choose
   **amount** for a fixed maximum, or **x bet amount** for a multiple of the starting bet (50 x bet amount with a starting bet
   of 0.0001 caps bets at 0.005).
3. Press **Add rule**. Pick a trigger after **IF** and an action after **THEN**.
4. Add more rules the same way. Drag a rule by the dots at its left, or use the up and down arrows, to change the order;
   **✕** deletes one. **Clear rules**, above the rules, removes them all after asking (the **Start with** values stay) so you can start over.
   The **Help** button at the bottom of the window (or **F1**) opens this guide at the builder.
5. Type a **Name** and press **Save and use** (or **Ctrl+S**). If a value is not allowed (for example a win chance of 120), a red message says which rule and why.
6. Try it with fake money first. **Simulate...**, at the top right, plays a million bets offline in its
   [own window](#the-simulate-window), even before you save. To watch it bet by bet, pick **Simulation (offline)** on the **Casino**
   page and press **Start betting**. Both use the same maths as the real casinos.

### Samples

The list at the top left of the Builder tab (**Pick a prebuilt strategy to see what it does**) holds prebuilt strategies. Pick one to read what it does, then press
**Load**: it replaces the **Start with** values and the rules (after asking, if there are rules), and nothing is saved until
**Save and use**. The samples marked *both* (Dice and Range Dice) or *Dice + Limbo* switch games with **Set game** and give each rule its game, as in [Rules for one game](#rules-for-one-game). All of them start at a bet of 0.0001, except **Start high, wind down**, which starts at 0.01; none of them beats the house edge, they show how the rules fit together.

| Sample | Game | What it does |
|---|---|---|
| Martingale with a loss cap | Dice | Doubles after a loss, resets after a win, stops after 8 losses in a row ([example 1](#martingale-with-a-loss-cap)). |
| Paroli (let wins ride) | Dice | Doubles after a win; resets after 3 wins in a row or after any loss. |
| D'Alembert | Dice | Adds one starting bet after a loss and takes one away after a win, with **Min bet** at the starting bet. |
| Switch sides on a cold streak | Dice | Raises the bet 50 % after a loss and switches High / Low after every 2 losses in a row; stops after 12. |
| Most overdue chance | Dice | Bets the most overdue of 10, 25 and 49.5 % after a loss ([example 5](#using-the-chances-tab-the-most-overdue-chance)). |
| Reach a target, then start again | Dice | Martingale that resets each time the partial profit reaches 0.002; stops at a loss of 0.02. |
| Start high, wind down | Dice | Starts at 0.01 and lowers the bet 10 % after every loss, down to 0.001 (**Min bet**); every 10 bets the win chance drops 5 points, down to 10 %. A win changes nothing; stops at a loss of 0.2. |
| Range martingale | Range Dice | A 49.5 % range around the middle with a martingale and a cap of 8 losses in a row. |
| Widen the range on losing streaks | Range Dice | A 0.5 % range that widens after 520 and 840 losses in a row ([the example](#example-widen-the-range-on-long-losing-streaks)). |
| Follow the last roll | Range Dice | A 25 % range that centres on the last roll after a loss and raises the bet 35 %. |
| Grow the range, then reset | Range Dice | Widens a 10 % range by 1 % after every loss, back to the start on a win or at 50 %. |
| Limbo martingale at 2x | Limbo | A 2.00x target (49.5 %) with a martingale and a cap of 8 losses in a row. |
| Limbo at 10x, slow climb | Limbo | A 9.90x target (10 %); raises the bet 12 % after a loss, resets after a win, stops after 40 losses in a row. |
| Limbo, lower the target while it misses | Limbo | Starts at 19.80x (5 %); every 5 losses in a row add 5 points to the chance, up to 49.5 % (2x), and a win goes back to 5 %. The bet stays the same; stops at a loss of 0.01. |
| Dice, then a Limbo shot on a cold streak | Dice + Limbo | Martingale on Dice; after 6 losses in a row it bets 8 times the starting bet on Limbo at 10x until a win, then goes back to Dice. Stops after 26 losses in a row. |
| Alternate Dice and Limbo | Dice + Limbo | Martingale at 49.5 % that moves to the other game after every loss; a win keeps the game and resets the bet. Stops after 10 losses in a row. |
| Dice, then Range Dice on a cold streak | both | Martingale on Dice that moves to Range Dice after 5 losses in a row and back to Dice on a win. |
| Alternate games after every loss | both | Martingale that moves to the other game after every loss; a Dice rule with **skip the rules below** stops the Range Dice rule from switching straight back. |
| Recover on a wide range | both | Flat bets on Dice; after 6 losses in a row an 80 % Range Dice bet at 4 times the stake, then back to Dice on a win. |
| Chase the middle on Range Dice | both | 25 % High on Dice; a roll in 4000-5999 moves it to Range Dice, where every loss centres the range on the last roll. |
| Take turns at each target | both | Martingale that changes game each time the partial profit reaches 0.001, resetting it. |

## The parts of a rule

![A rule with its parts](images/builder-martingale.png)

| Part | What it does |
|---|---|
| The six dots at the left | Drag them to move the rule: a coloured line shows where it will land. Dragging the title or summary does the same. Drag near the top or bottom edge of the list to scroll it; press **Esc** to cancel. The new order is not saved until **Save and use**. |
| The arrow before **Rule 1, 2, 3 ...** | Collapses the rule to its header, or opens it again; clicking the header does the same. Collapsing changes only the view, not the strategy. If **Save and use** finds a box that is not a number, the rule holding it opens. Loaded rules start collapsed. |
| **Rule 1, 2, 3 ...** | The rule's number, followed by what the rule says in one line. Rules are checked in this order. |
| **Any game / Dice / Range Dice / Limbo** | The game the rule belongs to (see [Rules for one game](#rules-for-one-game)). |
| **Enabled** | Untick it to keep a rule in the list without using it. A switched-off rule leaves no trace in the script except a comment. |
| The up and down arrows and **✕** in the rule's header | Move the rule up or down, or delete it. |
| **IF ...** | The trigger: *when* the rule fires. Some triggers need a number (for example the 1 in "Every 1 Losses"), a comparison ("at least 5") or a name. |
| **THEN ... / AND ...** | The actions: *what* happens when it fires, run top to bottom. Some actions need a value (for example 100 %). |
| **+ AND / + OR** | Add another condition to the same rule (see [below](#several-conditions-and-and-or)). |
| **+ Action** | Add another action to the same rule (see [below](#several-actions)). |
| The dots, the up and down arrows and **✕** on a condition or action | Move that part inside its rule, by dragging the dots or one step at a time, or remove it. A part cannot be dragged into another rule. They show when a rule has more than one. |
| **If this rule matches, skip the rules below** | When this rule fires, the rules under it are skipped for that bet. |
| **Stop the bot if this rule hits a limit** | When one of this rule's actions has to keep a value inside its limits, stop the bot instead of playing on (see [Limits of a rule](#limits-of-a-rule)). |

## The rules as a diagram

Press **Diagram** above the rules to see the strategy as a flow, and **List** to go back.

![The rules as a diagram](images/builder-diagram.png)

- It starts with the bet from **Start with**. After every bet the rules are checked from the top down, and the line on the left goes
  back up for the next bet. **Min bet** and **Max bet** show in the last step.
- Each rule has its conditions on the left. **yes** leads to its actions on the right, **no** down to the next rule.
- After its actions a rule goes on to the next one, unless the diagram says **Skip the rules below** or **The run ends**.
- A rule that is switched off is dimmed and marked *not checked*.

The diagram is for reading: click a rule to open it in the list and change it there. It follows the **Start with** values while
you change them.

## How the rules run

After **every bet** the rules are checked from the top to the bottom:

- A rule whose condition is true runs its action. Several rules can run on the same bet; the **lower rule wins** when two of them
  change the same thing (for example two rules that both set the bet amount).
- Tick **If this rule matches, skip the rules below** to stop right there when that rule fires (a "first match wins" list). If the
  rule does not fire, checking carries on with the next one.
- "Increase bet by 100 %" changes the **current** bet: +100 % doubles it, +50 % makes it one and a half times as large.
- **Reset bet amount** and **Reset win chance** go back to the starting values from the top of the page.
- After all the rules, the bet is kept within **Min bet** and **Max bet** from **Start with**, if you set them. This happens even
  when a rule skips the rules below it.

Two kinds of conditions behave differently:

- **Event conditions** (Every N, First streak) fire at a moment: when a streak reaches a length.
- **State conditions** (Profit, Balance, Variable, the Chance ones ...) are true or false right now, so they fire on **every bet
  while they stay true**. "Profit at least 5 → Increase bet" would keep increasing the bet on each bet once the profit is 5 or
  more. They fit best with actions like *Stop the bot*, *Set win chance* or *Reset ...*.

## Conditions: the IF part

A condition decides *when* a rule fires. Each entry below gives the condition's name as it appears after **IF**, what it needs,
and the Lua it becomes (*x* is your number, *op* the comparison).

The comparisons are **above** (`>`), **at least** (`>=`), **below** (`<`), **at most** (`<=`), **equal to** (`==`) and
**not equal to** (`~=`). An **event** condition fires at a moment (when a streak reaches a length); a **state** condition is true
or false right now and fires on every bet while it stays true (see [How the rules run](#how-the-rules-run)).

### Every

> **Condition** · event · Losses or Wins, N of 1 or more · Lua `not win and losestreak % N == 0` (just `not win` for N = 1)

Fires on the N-th, 2N-th, 3N-th ... result of that kind **in a row**. N = 1 means every such result.

*Every 1 Losses* fires on each loss. *Every 3 Wins* fires on the 3rd, 6th ... win of a streak.

### First streak of

> **Condition** · event · Losses or Wins, N of 1 or more · Lua `not win and losestreak == N`

Fires the moment a streak reaches exactly N, **once** per streak.

*First streak of 8 Losses* fires on the 8th loss in a row, not on the 9th.

### Every (any result)

> **Condition** · event · N of 1 or more · Lua `bets % N == 0` (always true for N = 1)

Fires on every N-th bet of the session, win or lose. *Every 10 (any result)* fires on bets 10, 20, 30 ...

### Total

> **Condition** · state · Losses or Wins, a number of 0 or more · Lua `losses op x`

The session's total number of wins or losses (not in a row) compared with a number. *Total Losses at least 50*.

### Profit

> **Condition** · state · any number · Lua `profit op x`

The session profit compared with a number. It is negative when you are behind. *Profit at least 0.01*.

### Partial profit

> **Condition** · state · any number · Lua `partialprofit op x`

The profit since the last [Reset partial profit](#reset-partial-profit) compared with a number. *Partial profit at least 0.002*.

### Loss

> **Condition** · state · a number of 0 or more · Lua `math.max(-profit, 0) op x`

The amount lost so far (0 while you are ahead) compared with a number. *Loss at least 0.02*.

### Balance

> **Condition** · state · a number of 0 or more · Lua `balance op x`

Your balance compared with a number. *Balance below 50*.

### Bet amount

> **Condition** · state · a number of 0 or more · Lua `nextbet op x`

The amount of the next bet, as the rules above have set it so far, compared with a number.
*Bet amount above 0.01* with *Reset bet amount* puts a ceiling on a growing bet.

### Win chance

> **Condition** · state · 0.01 to 98 · Lua `chance op x`

The win chance of the next bet in %, as the rules above have set it so far, compared with a number.
*Win chance below 10* with *Set bet amount 0.5*: bet less while aiming at a rare chance.

### Rolled number

> **Condition** · state · 0 to 99.99 · Lua `lastbet.roll op x`

The roll of the last bet compared with a number. *Rolled number below 5*. After a Limbo bet it is the multiplier drawn, so
*Rolled number at least 10* is a result of 10x or more.

### Variable

> **Condition** · state · a variable name and any number · Lua `var_name op x`

One of your own variables compared with a number (see [Variables](#variables)). *Variable streak at least 5*.

### Chance: rolls since win

> **Condition** · state · a chance, a side, a number of 0 or more · reads the Chances tab

The number of rolls since that side of that chance last would have won. *Chance 49.5 % High, rolls since win at least 12*.

### Chance: worst streak

> **Condition** · state · a chance, a side, a number of 0 or more · reads the Chances tab

The longest run without a win for that side of that chance so far. *Chance 10 % Low, worst streak above 60*.

### Chance: luck %

> **Condition** · state · a chance, a side, any number · reads the Chances tab

The real wins against the expected wins of that side of that chance, in percent. It is false until the odds predict at least
5 wins. *Chance 25 % High, luck at most -30*.

The three **Chance** conditions read the **Chances** tab: for a chance and a side they know what that side would
have won on **every roll** since the run began, whatever the script bet. High wins when the roll is in the top chance % of the
0 to 99.99 scale, Low when it is in the bottom chance %. The script keeps these counts itself, so the conditions work even with
**Track chances** turned off on the Chances tab.

### Currency

> **Condition** · state · is or is not, a coin symbol · Lua `string.upper(currency) == "ETH"`

The coin being bet **is** or **is not** a symbol such as `ETH` (case ignored). *Currency is DOGE* with *Set currency ETH*.

### Streak

> **Condition** · state · Losses or Wins, a comparison and a number · Lua `losestreak op x`

The current streak of losses (or wins) in a row. Unlike **Every** and **First streak**, it fires on every bet while it holds:
*Loss streak at least 500* is true on the 500th loss in a row and on each one after it.

### Last roll between

> **Condition** · state · is or is not, two whole numbers 0-9999 · Lua `lastbet.number >= a and lastbet.number <= b`

The last roll, on the 0-9999 scale that ranges use, **is** or **is not** between the two numbers (both included). Works with
Dice too: 0-9999 is the roll before it is shown as 0-99.99. After a Limbo bet it is 9900 divided by the multiplier drawn.

### Left edge / Right edge

> **Condition** · state · Range Dice · Lua `rangelow op x` / `rangehigh op x`

The low or high end of the range, 0-9999. *Left edge below 1000* fires once the range has been widened that far.

### Range width

> **Condition** · state · Range Dice · Lua `rangehigh - rangelow + 1 op x`

How many of the 10,000 rolls the range covers: 2500 for a 25 % Inside range.

### Game

> **Condition** · state · is or is not, Dice, Range Dice or Limbo · Lua `game == "range"`

The game of the next bet **is** or **is not** the one picked: the game from **Start with**, or the last one a
[Set game](#set-game) action chose. *Game is Range Dice* with *Set win chance 10* bets a different chance on each game.

## Actions: the THEN part

An action says *what* a rule does when it fires. Each entry gives the action's name as it appears after **THEN**, the value it
needs, and the Lua it becomes.

### Set win chance

> **Action** · 0.01 to 98 % · Lua `chance = x`

Bets at that win chance from now on.

### Increase win chance

> **Action** · a number of points above 0, with a lowest and a highest chance · Lua `chance_step(x, min, max)`

Adds points to the current win chance: 5 points take 49.5 % to 54.5 %. The result is rounded to 0.01 and kept between **min** and
**max** (0.01 to 98 at first); reaching past one of them counts as a [limit](#limits-of-a-rule). With Range Dice the range is resized
around its centre.

*Every 5 Losses* with *Increase win chance 5 points, max 49.5 %* bets safer the longer a streak lasts.

### Decrease win chance

> **Action** · a number of points above 0, with a lowest and a highest chance · Lua `chance_step(-x, min, max)`

Takes points from the current win chance: 5 points take 49.5 % to 44.5 %. **min** and **max** work as for
[Increase win chance](#increase-win-chance).

### Increase bet amount

> **Action** · a percent above 0 · Lua `nextbet = nextbet * (1 + x/100)`

Makes the current bet *x* % larger: 100 % doubles it, 50 % makes it one and a half times as large.

### Decrease bet amount

> **Action** · a percent between 0 and 100 · Lua `nextbet = nextbet * (1 - x/100)`

Makes the current bet *x* % smaller.

### Set bet amount

> **Action** · an amount above 0 · Lua `nextbet = x`

Sets the bet to a fixed amount.

### Reset bet amount

> **Action** · no value · Lua `nextbet = basebet`

Goes back to the starting bet from the top of the page. Nothing resets the bet by itself.

### Reset win chance

> **Action** · no value · Lua `chance = basechance`

Goes back to the starting win chance from the top of the page.

### Switch high / low

> **Action** · no value · Lua `bethigh = not bethigh`

Flips the side you bet on. With Range Dice it is called **Switch inside / outside**, and **Switch side** when a rule can change
the game. With Range Dice the range stays where it is, so the chance flips: 25 % Inside becomes 75 % Outside.

### Bet High

> **Action** · no value · Lua `bethigh = true`

Bets High (roll over) from now on. With Range Dice it is called **Bet inside**: win when the roll lands in the range. When a
rule can change the game it is called **Bet High / inside**.

### Bet Low

> **Action** · no value · Lua `bethigh = false`

Bets Low (roll under) from now on. With Range Dice it is called **Bet outside**: win when the roll lands out of the range. When a
rule can change the game it is called **Bet Low / outside**.

### Set variable

> **Action** · a variable name and a number · Lua `var_name = x`

Gives your variable a value (see [Variables](#variables)).

### Add to variable

> **Action** · a variable name and a number · Lua `var_name = var_name + x`

Adds to your variable; a negative number subtracts.

### Bet most overdue of

> **Action** · a list of up to 12 chances · Lua `ladder_pick({"10", "25", "49.5"})`

From a list of chances such as `10, 25, 49.5`, bets the chance and side that has gone longest without a win compared with how
long its chance averages. See [example 5](#using-the-chances-tab-the-most-overdue-chance).

### Reset partial profit

> **Action** · no value · Lua `resetpartialprofit()`

Sets the partial profit back to 0. It counts from the next bet; the session profit and the totals are untouched.

### Set currency

> **Action** · a coin symbol · Lua `currency = "ETH"`

Bets that coin (for example `ETH`) from the next bet on. The balance is read again from the site; bet amounts are **not**
converted, so reset or set the bet amount too.

### Add to bet amount

> **Action** · an amount, negative to deduct · Lua `nextbet = nextbet + x`

Adds a fixed amount to the current bet, or deducts it when negative. A deduction that would take the bet to 0 or below is not
made (with **Min bet** set, the bet goes to **Min bet** instead), and counts as a [limit](#limits-of-a-rule).

### Move left edge by / Move right edge by

> **Action** · Range Dice · a whole number, negative moves down · Lua `range_shift(-42, 0)` / `range_shift(0, 42)`

Moves one end of the range. *Move left edge by -42* and *Move right edge by 42* widen it by 84 rolls; the chance follows.
An end is kept inside 0-9999, and the range inside 0.01-98 %; either counts as a [limit](#limits-of-a-rule).

### Set left edge / Set right edge

> **Action** · Range Dice · a whole number 0-9999 · Lua `range_edges(1000, nil)` / `range_edges(nil, 1999)`

Puts one end of the range on that roll.

### Reset range

> **Action** · Range Dice · no value · Lua `range_edges(baselow, basehigh)`

Goes back to the range the strategy started with (**Win chance %** around **Range centre**).

### Centre range on / Centre range on last roll

> **Action** · Range Dice · a whole number 0-9999, or nothing · Lua `range_move(2500)` / `range_move(lastbet.number)`

Moves the range, keeping its width, so it is centred on that roll or on the last one. Near 0 or 9999 it is moved just enough
to stay inside the rolls.

### Set game

> **Action** · Dice, Range Dice or Limbo · Lua `game = "range"`

Bets that game from the next bet on. The win chance and the side carry over: High becomes inside the range, Low outside, and
back again. Limbo ignores the side and bets the target of the chance. Pick a game your casino has. See
[Range Dice in the builder](#range-dice-in-the-builder) and [Limbo in the builder](#limbo-in-the-builder).

### Stop the bot

> **Action** · no value · Lua `log(...)`, `stop()`, `return`

Ends the run, and the log says which rule stopped it. It must be the last action of its rule.

## Several conditions: AND and OR

A rule can have more than one condition, like "if x **and** y **or** z then ...". Press **+ AND** or **+ OR** under a rule to
add a part; each part has its own trigger. Drag a part by the dots at its left, or use the up and
down arrows next to it, to move it inside the rule; **✕** removes it. The part at the top is shown after **IF**.

**AND and OR stay where they are when a part moves**: swapping the two parts of "x OR y" gives "y OR x". In a rule that mixes AND
and OR the meaning can still change, because other parts now stand on each side of them ("x AND y OR z" with z moved to the top
is "z AND x OR y"), so read the one-line summary in the rule's header after a move.

![AND, OR and "skip the rules below"](images/builder-andor.png)

In the picture:

- Rule 1 fires on the **third loss in a row AND** only if the **balance is above 50**. It sets the win chance to 80 %, and
  because **skip the rules below** is ticked, rule 2 is not even looked at on that bet.
- Rule 2 fires after **every win OR** when the **rolled number is below 5**, and puts the win chance back.

**AND binds tighter than OR**, as in most programming languages: "x OR y AND z" means "x OR (y AND z)". There are no brackets to
change that. If you need a different grouping, split it into several rules, or edit the Lua. A rule can have up to 8 extra
conditions.

## Several actions

One rule can do several things when it fires: press **+ Action** under it. The first action is shown after **THEN**, the others
after **AND**, and they run **top to bottom**, so the order matters: *Set bet amount 4* then *Increase bet amount 100 %* bets 8,
the other way round bets 4. Drag an action by the dots at its left, or use the up and down arrows next to it, to change the order, and **✕** to remove it. A rule can have up to
8 extra actions. **Stop the bot** ends the rule, so it must be the last action.

## Variables

A **variable** is a number you name yourself. It starts at **0** when the run starts and keeps its value for the whole run. Use
**Set variable** and **Add to variable** to change it and the **Variable** condition to look at it. Names may contain letters,
digits and `_`, must not start with a digit, and are at most 32 characters; capital letters matter (`Streak` and `streak` are
different variables).

Variables are how you count things the builder has no condition for. In the generated Lua a variable called `streak` is
`var_streak`, so it can never clash with the script's own names (`win`, `chance`, `nextbet` ...).

## Examples

All of these are real: you can rebuild them in a minute, and the Lua shown is what the builder writes. (The first comment lines
of the file, which hold the rules so the builder can reopen them, are left out here.)

> **A word of caution.** Every bet has a built-in house edge (1 % at the supported casinos). No set of rules changes the odds
> of a single roll, and a streak of losses does not make a win "due". Rules like these change **how much you risk and how fast**,
> not whether the casino has the edge. Use the simulator, and bet only what you can lose.

### 1. Martingale with a loss cap

Double the bet after every loss, go back to the starting bet after a win, and stop after 8 losses in a row so one bad streak
cannot grow without limit.

![Martingale with a loss cap](images/builder-martingale.png)

```lua
basebet    = 0.0001
basechance = 49.5
bethigh    = true

nextbet = basebet
chance  = basechance

function dobet()
  -- 1. On Every 1 losses > increase bet by 100%
  if not win then
    nextbet = nextbet * 2
  end
  -- 2. On Every 1 wins > reset bet amount
  if win then
    nextbet = basebet
  end
  -- 3. On First streak of 8 losses > stop the bot
  if not win and losestreak == 8 then
    log("On First streak of 8 losses > stop the bot")
    stop()
    return
  end
end
```

Why it is written this way: rule 3 uses **First streak of 8**, which fires once when the streak reaches 8, right after rule 1 has
doubled the bet for that loss. At the starting bet of 0.0001 the 8th loss means the last bet was 0.0128.

### 2. Take profit and stop loss

Stop when the session is 0.01 ahead, or when 0.02 has been lost.

![Take profit and stop loss](images/builder-limits.png)

These are *state* conditions, so they are checked after every bet and the run ends the first time one is true. (The **Limits**
page has *Safety limits* that do the same thing for every strategy; a rule is useful when you want the limit to be part
of this one strategy, or to combine it with other conditions.)

### 3. Cool-down with AND, OR and "skip the rules below"

After 3 losses in a row, if the balance is still above 50, bet at a safer 80 % win chance. Go back to the starting chance after
a win, or after a very low roll.

![AND, OR and skip the rules below](images/builder-andor.png)

```lua
function dobet()
  -- 1. On First streak of 3 losses and Balance above 50 > set win chance 80% (skips the rules below)
  if (not win and losestreak == 3) and (balance > 50) then
    chance = 80
    return
  end
  -- 2. On Every 1 wins or Rolled number below 5 > reset win chance
  if (win) or (lastbet.roll < 5) then
    chance = basechance
  end
end
```

Each part of a rule is wrapped in brackets in the Lua, and **skip the rules below** becomes a `return` after the rule's actions.

### 4. Your own counter with a variable

Count the losses in a row with a variable of your own, and raise the bet by 50 % on every loss once there are 5 or more.

![A counter with a variable](images/builder-variables.png)

```lua
-- your variables, all start at 0
var_streak = 0

function dobet()
  -- 1. On Every 1 losses > add 1 to variable streak
  if not win then
    var_streak = var_streak + 1
  end
  -- 2. On Every 1 wins > set variable streak to 0
  if win then
    var_streak = 0
  end
  -- 3. On Variable streak at least 5 > increase bet by 50%
  if var_streak >= 5 then
    nextbet = nextbet * 1.5
  end
end
```

The same idea works for anything you want to count: bets since the last win, wins since a rule last fired, a "danger level"
that two different rules raise and lower.

### 5. Using the Chances tab: the most overdue chance

After every loss, switch to the chance and side that has gone longest without a win compared with its own average, out of
`10, 25, 49.5`. Go back to the starting chance after a win. As a safety net, stop if High at 49.5 % has gone 12 rolls without a win.

![The most overdue chance](images/builder-chances.png)

How the **overdue** score works: for each chance and side, the number of rolls since it last would have won is multiplied by
its chance, so a rare chance is not picked only because it is naturally rare. Remember that rolls are independent: "overdue"
is a way of choosing, not a prediction.

Because these rules read the Chances tab, the chances they use (10, 25, 49.5) are counted from the **first roll of the run**,
for both sides, up to 30 different chances in one strategy.

### 6. Reach a target, then start again (partial profit)

Double after every loss as in example 1, but each time the profit since the last reset reaches 0.002, go back to the starting
bet and start counting again.

![Reach a target, then start again](images/builder-partial.png)

Rules 2 and 3 have the same condition on purpose: rule 2 resets the bet, rule 3 resets the **partial profit** counter (the
session profit and the totals are untouched). The reset counts from the next bet.

## Range Dice in the builder

Set **Game** under **Start with** to **Range Dice** to bet a range instead of High or Low. The side is now **Inside** (win when
the roll lands in the range) or **Outside**. The starting range wins the **Win chance %** and is centred on **Range centre**
(0-9999, 5000 = the middle): 25 % Inside around 5000 bets In `3750-6249`; 25 % Outside bets Out `1250-8749`, which wins on the
25 % of rolls outside that window.

From then on the **range ends are what the strategy keeps**, and the chance follows them:

- The [range actions](#move-left-edge-by-move-right-edge-by) move, set, centre or reset the ends. The chance becomes what the new
  range wins, so moving the ends apart makes an Inside bet more likely to win.
- **Set**, **Increase**, **Decrease** and **Reset win chance** resize the range to the new chance **around its current centre**.
- **Switch inside / outside**, **Bet inside** and **Bet outside** keep the range and flip which side wins, so the chance flips too:
  25 % Inside becomes 75 % Outside on the same numbers.
- The [range conditions](#left-edge-right-edge) read the ends and the width; **Win chance** reads the chance the range wins.
- The **Chance** conditions still read the Chances tab, which counts High and Low of each chance.
- The side is one setting for Dice and Range Dice (`bethigh`): High is inside, Low is outside. A [Set game](#set-game) action changes the
  game during the run and keeps the chance and side: switching to Range Dice builds a range for the current chance around the
  current centre. The range actions do nothing while another game is bet. The [Game](#game) condition checks which game is being
  bet. Once a rule can change the game, the side actions show both names, such as **Bet High / inside**.
- **Bet most overdue of** picks a High or Low side, so it works only in a rule that runs on Dice alone. The range conditions and
  actions, the other way round, work only in a rule that runs on Range Dice alone (see below).

## Limbo in the builder

Pick **Limbo** as the **Game** under **Start with**. The **Side** box makes way for **Target**, the multiplier that the win chance
bets: 49.5 % shows 2.00x, 10 % shows 9.90x. For a given target, type 99 divided by it as the chance (9.9 for 10x). How the game
works is under [Limbo](#limbo).

- The **win chance** conditions and actions work as for Dice and move the target: a lower chance is a higher target. The rules
  keep the chance between 0.01 and 98 %, so targets go from 1.01x to 9,900x.
- **Bet High**, **Bet Low** and **Switch high / low** change nothing on a Limbo bet, only on a later Dice or Range Dice bet.
- **Bet most overdue of** and the range conditions and actions are not offered in a Limbo rule.
- [Rolled number](#rolled-number) reads the multiplier drawn: *Rolled number at least 100* fires after a result of 100x or more.
- [Set game](#set-game) moves between Limbo and the other games and keeps the chance. To bet another chance on the new game, add
  **Set win chance** to the same rule.

Five [samples](#samples) use Limbo, two of them together with Dice.

### Rules for one game

Every rule has a game box in its header: **Any game**, **Dice**, **Range Dice** or **Limbo**. A rule for one game is checked only while
that game is bet (the game as set so far, so a **Set game** in a rule above counts); **Any game** rules are always checked.

The conditions and actions a rule offers follow the games it can run on: its own game, narrowed to the games the strategy bets.

| The rule runs on | It offers |
|---|---|
| Dice alone | the Dice lists: **Bet High**, **Bet Low**, **Bet most overdue of** ... |
| Range Dice alone | the Range Dice lists: **Bet inside**, **Bet outside**, the range conditions and actions |
| Limbo alone | what Dice offers, without **Bet most overdue of** |
| more than one game | only what suits them all; no range actions, no **Bet most overdue of**. With Range Dice among them, both side names (**Bet High / inside**) |

So in a strategy that bets one game only, **Any game** simply means that game; set a rule's game only when the strategy can
switch games. A rule for a game the strategy never bets is refused when you press **Save and use**.

### Limits of a rule

An action sometimes asks for something that cannot be bet: a range end below 0 or above 9999, a range that would win less than
0.01 % or more than 98 %, a win chance past the **min** or **max** of **Increase** / **Decrease win chance**, a bet of 0 or less
(**Add to bet amount** with a negative number), or a bet past **Min bet** / **Max
bet**. Normally the nearest allowed value is used and the bot plays on. Only a rule that changes the bet answers for **Min bet**
/ **Max bet**: a bet another rule pushed past them is not its limit. Tick **Stop the bot if this rule hits a limit** on a rule to
stop instead, with a line in the log saying which rule it was.

### Example: widen the range on long losing streaks

| Rule | IF | THEN |
|---|---|---|
| 1 | Every 1 Wins | Reset range, and Reset bet amount |
| 2 | First streak of 520 Losses | Move left edge by -42, Move right edge by 42, Increase bet amount 200 % |
| 3 | First streak of 840 Losses | Move left edge by -84, Move right edge by 84, Increase bet amount 200 % |

With **Range Dice**, a small chance such as 0.5 % and **Inside**, the range grows each time the streak gets longer and goes back
to its starting size on a win. Tick **Stop the bot if this rule hits a limit** on rules 2 and 3 to stop rather than keep a range
end at 0 or 9999.

## Saving, loading and editing the Lua

- **Save and use** writes the Lua to a script with the strategy's **Name** in your scripts folder and selects it on the Strategy
  page; without a name it is `Builder.lua`. Pressing it again overwrites that script, so keep a copy under another name if you edit
  it by hand. To make a variation, change the **Name** before you save: the old script stays as it was.
- WinLabs asks before the builder replaces a script it did not load its rules from.
- If you leave the **Builder** tab with changes that are not saved yet, WinLabs asks first: **Save and use** saves them and
  goes on (if a value is not allowed, you stay on the page and the red message says why), **Don't save** goes on and keeps
  them in the builder without changing the script (you are not asked again until the next change), and **Cancel** stays.
  During a run, when **Save and use** is off, the choice is **Leave unsaved** or **Stay**. A builder popped out into its own
  window stays open whatever page you pick, so nothing is asked then.
- Selecting a script the builder wrote, on the **Programmer** tab, shows its rules on the Builder tab. If the builder has
  changes that are not saved yet, WinLabs asks first: **Load the rules** replaces them, **Keep my changes** leaves the builder
  as it is.
- If a script's rules cannot be opened (made with a newer WinLabs, or a value this version no longer allows), the Builder
  page says why in red and starts empty, so **Save and use** cannot quietly write other rules over that script.
- If the Lua of a builder script was changed by hand after the builder wrote it, the Builder tab shows the rules it was made
  from and says in red that **Save and use** replaces those changes. (Scripts written by older versions of WinLabs cannot
  tell, so they are not flagged.)
- The rules are stored in a comment at the top of the script. Whenever you select it in the list of the Programmer tab, the
  Builder tab shows its rules again.
- **Save to file...** and **Open file...** keep a strategy in a separate `.dbstrategy` file (readable JSON) that you can back up
  or send to someone. Opening one fills the Builder tab; press **Save and use** to turn it into a script.
- Files made with an older version always open; new options simply start switched off.
- The generated Lua is an ordinary script. Open the **Programmer** tab to read it, and see [Lua scripts](#getting-started) above for
  everything you can add by hand. If you change it there, remember the Builder will overwrite those changes the next time you save.

## Limits and good habits

| | |
|---|---|
| Rules per strategy | up to 200 |
| Extra conditions (AND / OR) per rule | up to 8 |
| Different chances used by the Chance conditions | up to 30; a **Bet most overdue** list has up to 12 |
| Win chance | 0.01 to 98 |
| Variable names | letters, digits, `_`; up to 32; not starting with a digit |

Good habits:

- **Simulate it first** ([The Simulate window](#the-simulate-window)), over many bets and [many runs](#many-runs), and look at the worst run, the
  largest drawdown and the longest losing streak, not only at the profit.
- **Always add a stop**: a *Stop the bot* rule, or the safety limits on the Limits page. A rule that raises the bet can grow it
  very quickly.
- **Mind the order**: the lower rule wins when two rules change the same thing, so put the general rules first and the
  exceptions below them.
- **Prefer "First streak of N" for a one-time action** and "Every N" for a repeating one.
- Name variables for what they count (`streak`, `since_reset`).

What the builder cannot do (use the Lua editor for these; [Lua scripts](#getting-started) has the details): compare one variable with another, or group
conditions with brackets.

## Troubleshooting

**"Rule 3: the win chance must be between 0.01 and 98."** A value is outside its allowed range. The message names the rule
(and the condition or action inside it, when it is not the first). Fix it and press **Save and use** again.

**My rule fires on every bet.** It is probably a *state* condition (Profit, Balance, Variable, a Chance condition ...), which is
true on every bet while it stays true. Use **First streak** or an **Every N** event instead, or add a second condition that turns
it off, or reset what it looks at (a variable, the partial profit) with another rule.

**The bet keeps growing even after a win.** Add a rule *Every 1 Wins → Reset bet amount*. Nothing resets the bet by itself.

**The Builder tab is empty after I selected a script.** Only scripts made by the Builder carry their rules. Any other script
is just Lua, and the Builder tab keeps whatever it showed before.

**The "Save and use" button is greyed out.** It is disabled while a run is active, because it would replace the script that is
running. Stop the run first.

**The run stopped by itself.** The [status line](#the-status-line) says why, and the Console tab keeps it: a *Stop the bot* rule writes which rule stopped it, and the safety limits on the
Limits page write their own reason.

**Start betting does nothing but show a red line.** The line, above the run buttons, says what is missing: an API key, a number on the
Limits page, or a mistake in the script. Put it right and start again.

**The Console tab says "Error: ..." or WinLabs closed on an error.** The full details of every unexpected error are written to
`Logs\errors.log` in the data folder (**Settings** page, **Open data folder**), without your API key. Send that file along when
you report the problem.
