---
id: letmeafk
name: "LetMeAFK"
type: smod
summary: "Keeps you from going AFK on Starling, with timed actions and auto-logout."
description: "Keeps you from going AFK: timed jumps, sneak, swing, punch, use, a WASD walk cycle, camera moves, spin, auto-eat, hotbar shuffling, offhand swaps, inventory opens, chat messages, auto-commands, auto-disconnect, disconnect on damage and auto-logout. Many servers forbid AFK automation — check the rules first."
author: SkyeSlav
license: MIT
source: "https://github.com/SkyeSlav/letmeafk"
icon: "https://raw.githubusercontent.com/SkyeSlav/letmeafk/refs/heads/main/smod/icon.png"
image: "https://raw.githubusercontent.com/SkyeSlav/letmeafk/refs/heads/main/banner.png"
screenshot:
  - "https://raw.githubusercontent.com/SkyeSlav/letmeafk/refs/heads/main/smod/page/letmeafk-timer.jpg"

download: "https://github.com/SkyeSlav/letmeafk/releases/latest"
---

Keeps you from going AFK. Toggle it with `/lmafk` or F8 and it moves, jumps, sneaks, swings, punches and uses the held item on timers, walks a WASD cycle, turns the camera, swaps the hotbar and offhand, opens the inventory, eats when hungry, chats on a schedule or sends a small command instead, and logs out after a set time.

It can disconnect you when a non-ignored player comes within your set radius, or the moment you take damage, if those are on. It warns in chat at 80% of the logout timer, then logs out at 100%. The `[AFK] mm:ss` HUD timer shows how long you have been AFK.

Commands: `/lmafk` and `/letmeafk`. All 41 settings are on the settings page, grouped into eight clusters: Actions, Camera, Timing, Eating, Items, Chat, Safety and Display. Chat lines carry an amber bold `[LetMeAFK]` tag and a moon-grey message. AFK automation is against the rules on many servers — check each server's rules before you turn it on. Built for Sunrise; also runs on Starling, which is built on Sunrise.
