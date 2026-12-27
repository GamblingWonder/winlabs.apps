<div align="center">

# WinLabs

**Build, test and run dice-betting strategies, with the numbers in plain view.**

[![Latest release](https://img.shields.io/github/v/release/GamblingWonder/winlabs.apps?label=release&color=35c7d0)](https://github.com/GamblingWonder/winlabs.apps/releases/latest)
![Platform: Windows](https://img.shields.io/badge/platform-Windows-0078d4)
![.NET 10](https://img.shields.io/badge/.NET-10-512bd4)

[Download](https://github.com/GamblingWonder/winlabs.apps/releases/latest) ·
[Screenshots](#screenshots) ·
[Quick start](#quick-start) ·
[User guide](docs/help.md) ·
[Development](docs/development.md)

<img src="docs/images/app-session.png" alt="The WinLabs Session page after a simulated run: profit chart, bet sizes and the latest bets" width="900">

</div>

WinLabs is a Windows app that runs betting strategies on dice casinos. Make a strategy from IF/THEN rules or write it in
Lua, try it offline with fake money, then run it on DuckDice, WolfBet, SpinBazz or Stake with your own account.

> [!WARNING]
> Gambling loses money over time: every bet has a house edge, and no strategy removes it. Try every strategy in the
> simulation first, set the safety limits, and never bet money you cannot afford to lose.

## Features

- **Strategy builder**: 22 conditions and 26 actions, no code needed. The result is a normal Lua script you can read and edit.
- **Lua editor**: colours, autocomplete, syntax check and help on every name. Scripts written for DiceBot run unchanged.
- **Offline simulation**: up to 100 million bets in one run, or up to 1,000 runs compared side by side.
- **Three games**: Dice, Range Dice and Limbo, depending on the casino.
- **Safety limits**: stop-loss, take-profit, largest bet and number of bets. A live run always asks before the first bet.
- **Live numbers**: nine charts you can arrange, plus luck, drawdown, streaks and what every win chance would have done.
- **Remote control**: watch and drive several bots from one dashboard, including a bot without a window on Windows or Linux.
- **Careful with secrets**: saved API keys are encrypted for your Windows user. Scripts run in a sandbox, without files or network.

## Screenshots

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/builder-window.png" alt="The strategy builder with three IF/THEN rules"><br>
      <b>Strategy builder</b>: IF/THEN rules, no code
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/builder-diagram.png" alt="The rules of a strategy drawn as a diagram"><br>
      <b>Diagram</b>: any strategy's rules as a flow chart
      <br><br>
      <img src="docs/images/app-strategy.png" alt="The Lua editor with a sample script"><br>
      <b>Lua editor</b>: write or change the script yourself
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/images/app-simulate.png" alt="The Simulate window after one simulation"><br>
      <b>Simulate</b>: one strategy over many bets, offline
    </td>
    <td valign="top">
      <img src="docs/images/app-simulate-runs.png" alt="The Simulate window comparing 1,000 runs"><br>
      <b>Many runs</b>: how often it ends ahead, and how often it goes broke
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/images/app-dashboard.png" alt="The Dashboard tab with profit, bet size, drawdown and win rate charts"><br>
      <b>Dashboard</b>: nine charts to pick, move and resize
    </td>
    <td valign="top">
      <img src="docs/images/app-stats.png" alt="The Stats tab with luck, return, drawdown and streaks"><br>
      <b>Stats</b>: luck, return, drawdown and streaks
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/images/app-chances.png" alt="The Chances tab with a ladder of win chances"><br>
      <b>Chances</b>: what each win chance would have done
    </td>
    <td valign="top">
      <img src="docs/images/app-limits.png" alt="The Limits page with stop-loss, take-profit and bet limits"><br>
      <b>Limits</b>: when a run must stop
    </td>
  </tr>
</table>

## Install

1. Download `WinLabs-win-Setup.exe` from the [latest release](https://github.com/GamblingWonder/winlabs.apps/releases/latest).
2. Run it. WinLabs installs for your Windows user, without admin rights.

The release also has a portable zip. WinLabs needs 64-bit Windows and the .NET 10 Desktop Runtime, which the installer adds if
it is missing. New versions install from the **Updates** page; your scripts, settings and bets are kept.

## Quick start

1. **Casino** page: pick **Simulation (offline)**.
2. **Strategy** page: load a prebuilt strategy on the **Builder** tab and press **Save and use**, or pick a sample script on the
   **Programmer** tab.
3. Press **Simulate...** to see what it does over many bets.
4. **Limits** page: switch on at least **Stop after losing**.
5. Press **Start betting** and watch the **Session** page.

When the strategy behaves as you expect, pick a live casino, paste your API key and press **Connect / log in** to load your coins.

## Supported casinos

| Casino | Games | What you need |
|---|---|---|
| Simulation (offline) | Dice, Range Dice, Limbo | nothing: fake money, same maths as the real casinos |
| DuckDice | Dice, Range Dice | a [Bot API key](https://duckdice.io/bot-api); can also bet towards a wagering bonus or a Time Limited Event |
| WolfBet | Dice | the API token from your account (Settings, API) |
| SpinBazz | Dice (Speed Dice, EUR or USD) | an API key, after support switches on the [dice API](https://www.spinbazz.com/dice-api) for you |
| Stake | Dice, Limbo | the API token from your account (Settings, Security) |

Stake has no published bot API: WinLabs uses the site's own web API, so start with a very small bet. The first connection opens a
Stake window for its Cloudflare check.

## A strategy in Lua

`dobet()` runs after every bet and decides the next one. This one doubles after a loss and gives up after 8 losses in a row:

```lua
basebet = 0.0001
chance  = 49.5          -- win chance in percent
bethigh = true          -- roll high
nextbet = basebet       -- the first bet

function dobet()
  if win then
    nextbet = basebet
  elseif losestreak >= 8 then
    log("8 losses in a row, stopping.")
    stop()
  else
    nextbet = nextbet * 2
  end
end
```

Fifteen sample scripts come with the app. The [guide](docs/help.md#getting-started) covers every variable and function, and the
[Strategy builder](docs/help.md#strategy-builder) with worked examples.
