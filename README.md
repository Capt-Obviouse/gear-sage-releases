# Gear Sage

A desktop app for finding gear upgrades in **Path of Exile 2**.

Import your character, pick the piece of gear you want to replace, and Gear Sage opens the official
trade site with the right search already filled in: the mods your build wants, real tier minimums,
your price limit and the level you can equip.

## Download

Get the latest version from **[Releases](https://github.com/Capt-Obviouse/gear-sage-releases/releases/latest)**.
Nothing else needs to be installed; Java is built in.

| System | File | How to run |
| --- | --- | --- |
| Windows 10/11 | `Gear-Sage-…-windows.zip` | Unzip anywhere, open the `Gear Sage` folder, run `Gear Sage.exe`. |
| Mac (Apple Silicon) | `Gear-Sage-…-mac-arm64.dmg` | Open the dmg and drag Gear Sage into Applications. |

**First launch warnings.** The app isn't code-signed, so your computer will be cautious the first time:

- **Windows:** if "Windows protected your PC" appears, click **More info**, then **Run anyway**.
- **Mac:** if it says the app can't be opened, go to **System Settings → Privacy & Security**,
  scroll down and click **Open Anyway**. If it says the app is "damaged", open Terminal and run
  `xattr -dr com.apple.quarantine "/Applications/Gear Sage.app"`, then open it again.

## What it does

- **Import a character** from a Path of Building code or pobb.in link. On poe.ninja, open your
  character and use its "Copy PoB code" button. Save several characters and switch between them.
- **See every equipped item** with each mod's tier, e.g. "T3 of 6".
- **Build a trade search** for any slot: add mods, pick a tier and the minimum is set for you.
  Choose instant buyout or in-person trades, rarity, a max price and a max required level.
- **Build priorities:** list the stats your build cares about and their weights, and the search
  ranks results by them. Resistances can be set to "just need enough", so items aren't ranked
  higher for piling on resistances you don't need.
- **Resistance balancing:** with a Path of Building code, Gear Sage knows how far over the cap each
  resistance is, so a replacement only has to give what you'd actually be short of.
- **Try an item:** copy an item in game (Ctrl+C) or from the trade site, paste it in, and see what it
  does to your resistances, life, attributes, requirements and priority score, including whether a
  flux could fix a resistance that falls short.
- **Compare items:** paste several trade listings for the same slot and see them side by side: score
  gain, price, score per divine, resistances after the swap, life and requirements. It says which is
  the biggest upgrade, which is the best value, and what the extra cost of a pricier item buys.
  Rings are tried in both ring slots.
- **Equip what you buy:** after buying an item, equip it in the app (from Try an item or Compare items)
  so your resistances stay right without waiting for a new Path of Building code. Undo is one click.
- **Update from game:** changed a rune, quality or craft? Copy the item in game (Ctrl+C) and paste it into
  "Update from game..." to keep Gear Sage in step.
- **Live currency rates** from poe.ninja, so a "max 1 divine" search also finds listings priced in
  exalted orbs at the real rate.

Weighted (ranked) searches need you to be logged in to pathofexile.com in your browser.

## Your data

Characters, settings and a log file are stored on your computer in a `.gear-sage` folder in your
home folder. Nothing is sent anywhere unless you send a report.
The app only talks to pathofexile.com (trade search data), poe.ninja (currency rates), pobb.in and
GitHub (game data from Path of Building).

## Problems or ideas

Use **Report a bug** or **Send feedback** at the bottom right of the app. A report includes what you
write, the app version and your operating system. You choose whether to add a screenshot of the app,
its log file, and your character's Path of Building code. If something crashes, the app offers to
send a report with the error details.

---

This product isn't affiliated with or endorsed by Grinding Gear Games in any way.
