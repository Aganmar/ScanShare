# Changelog

## 0.7.5
- Fixed: a scan that was cut short (for example by searching mid-scan or leaving the AH) could be shared as a full scan. Auctionator reports these as complete, so ScanShare now checks the scan's size against your recent full scans and doesn't share ones that are far smaller.
- Fixed: entering an instance during a transfer threw it away, so the whole price list was sent again each time you came out. Transfers now stop when either player enters an instance and continue where they left off afterwards (both players need 0.7.5).
- An error in ScanShare can no longer interrupt an Auctionator scan.

## 0.7.4
- Fixed "Ignored oversized transfer": a sync after a few days apart could exceed the 400-message limit and be rejected. Transfers now send the newest prices first and stop at 400 messages, so every version accepts them; the rest comes with the next scan. New versions also accept larger transfers.
- Asks the game's compression to favour smaller output.
- Fixed chat spam ("No player named ... is currently playing") when the player receiving your prices logs out mid-transfer: the transfer to them is cancelled and those messages are hidden.

## 0.7.3
- No more freeze when someone requests your prices: data is compressed with the game's built-in compression (near-instant) instead of in Lua, and the price list is built over several frames. Still compatible with earlier 0.7 versions.
- Quieter chat: one line when a transfer starts and one when it finishes (progress lines only with debug on).
- New option: reset Auctionator's autoscan timer after a sync, as if you'd scanned when the sender did. On by default for your partner and trusted characters, off by default for everyone else.

## 0.7.2
- Fixed: price data went out in one burst instead of being paced, which could disconnect you after a scan. Sending is now limited to 2 messages a second, so a full sync takes about a minute.

## 0.7.1
- A scan is only shared once Auctionator has finished it. Before, other players could sync while your scan was still running and get your old prices marked with the new scan's time.
- Auctionator's full (replicate) scans now count as scans too.
- Price data is held while Auctionator is scanning and resumes when the scan ends, to avoid disconnects during scans. Your own scans also don't start pulling data from others.
- Sends at half the previous rate (about 0.5 KB/s).

## 0.7.0
- New message channel and saved-settings format. Earlier versions don't sync with 0.7.0, so update every character.

## 0.6.0
- **Sync with:** everyone (realm channel), guild only, or partner & trusted only. Your partner and trusted characters are always included.
- **Pauses in instances:** dungeons, raids, battlegrounds, arenas and scenarios (on by default). While paused it neither listens nor sends.
- Answers arrive on the same channel the question was asked on (fixes guild-only mode).
- Options page: sync scope and instance pause settings.
- Add-on icon in the in-game AddOns list.
- Licensed under GPL-3.0.

## 0.5.0
- Options page (*Options → AddOns → ScanShare*, or `/scanshare`) with status, settings, partner, trusted and blocked lists.
- EllesmereUI styling when installed.

## 0.4.0
- Neutral (goblin) AH support: scans are tagged faction or neutral; choose which you accept.
- Data poisoning protection with automatic blocking.

## 0.3.0
- Trust and block lists.

## 0.2.0
- Public channel: other users are found automatically; one answer per query; queued transfers.
- `/scanshare debug` shows the channel and logs every message.

## 0.1.0
- First version: partner sync of the full Auctionator price database, compressed delta transfers.
