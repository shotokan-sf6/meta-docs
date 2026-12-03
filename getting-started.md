# Getting started: record your own replays and query SHOTOKAN with Claude

This guide takes a new player from nothing to:
1. **Recording** their own SF6 replays as frame-by-frame capture files.
2. **Reviewing** them with Claude Code and the SHOTOKAN plugin, building a personal history database (`sf6.db`).
3. Running a **local MCP server** (Docker) over that database.
4. Connecting to the **SHOTOKAN site's MCP server** (`https://shotokan.hogberg.dev/mcp`), so Claude can compare your numbers with the site's baselines: notable players, everyone on your character, your MR band.

Your own data stays on your machine. Claude reads both servers and does the comparison in the conversation.

Written for Windows (SF6 on Steam). Budget about an hour the first time.

---

## 1. What you need

| Thing | Why | Where |
|---|---|---|
| SF6 on PC (Steam) | The replays | |
| REFramework for SF6 | Runs the capture scripts inside the game | [Nexus Mods](https://www.nexusmods.com/streetfighter6/mods/73) |
| Python 3.10+ | The review tools | [python.org](https://www.python.org/downloads/); tick "Add python.exe to PATH" |
| Git | Getting the repos | [git-scm.com](https://git-scm.com/download/win) |
| Docker Desktop | The local MCP server | [docker.com](https://www.docker.com/products/docker-desktop/) |
| Claude Code | The assistant that runs the reviews | Needs a Claude Pro or Max plan (or an API key) |
| A SHOTOKAN token | Access to the site's MCP server (by invitation) | Ask the site owner |
| OBS (optional) | Video of each replay | [obsproject.com](https://obsproject.com/) |

Check the basics in PowerShell:
```powershell
python --version      # 3.10 or newer
git --version
docker --version      # Docker Desktop must be running
```

## 2. Install Claude Code

In PowerShell:
```powershell
irm https://claude.ai/install.ps1 | iex
```
Then open a new PowerShell window and run `claude` once to sign in. More options (and troubleshooting) are in Anthropic's [Claude Code docs](https://docs.claude.com/en/docs/claude-code/overview).

## 3. Make a coaching folder and install the SHOTOKAN plugin

Pick a folder for everything SHOTOKAN (replays, history database, tools). The examples use `D:\SF6-Coaching`.
```powershell
mkdir D:\SF6-Coaching
cd D:\SF6-Coaching
claude
```
Inside Claude Code, add the plugin and install it:
```
/plugin marketplace add shotokan-sf6/claude-brain
/plugin install shotokan@shotokan-sf6
```
Restart Claude Code in the same folder, then say:
> set up SHOTOKAN

The `shotokan-setup` skill asks for your in-game name, CFN ID (the number in your Buckler profile URL, `streetfighter.com/6/buckler/profile/<ID>`), main character and control type. It then:
- creates `replays\`, `history\`, `observations\` and `tools\` in the coaching folder;
- copies the Python tools in and creates your history database, `history\sf6.db`;
- writes `shotokan.json` (your player config; every other skill reads it);
- copies the capture scripts into the game (next step).

## 4. Capture scripts in the game (REFramework)

1. Install REFramework from the link above (unzip `dinput8.dll` into the game folder, usually `C:\Program Files (x86)\Steam\steamapps\common\Street Fighter 6\`).
2. The setup skill copies these from the plugin. If it couldn't reach the game folder, copy them yourself:
   - `mods\autorun\*.lua` (`capture_replay.lua`, `export_moves.lua`, `batch_replays.lua`) into `Street Fighter 6\reframework\autorun\`
   - `mods\data\` into `Street Fighter 6\reframework\data\`
3. Start SF6. The REFramework menu (Insert key) should show **Replay Capture** under Script Generated UI.

**Recording by hand:** watch any replay in SF6 (CFN > Replays). When it ends, `capture_replay.lua` saves `<ReplayID>.json` in `reframework\data\`. Claude moves captures into your `replays\` folder when it reviews them.

## 5. Recording many replays at once (optional)

`tools\batch\batch_record.py` plays a list of replays by ID with no one at the controls, saves each capture and (optionally) records it in OBS. Install its packages once:
```powershell
py -m pip install obsws-python python-dotenv
```
Then in Claude:
> record these replays: ID1 ID2 ID3

or, for your newest games from Buckler, "pull my last 10 replays and record them". Pulling IDs needs your Buckler session cookie in `tools\batch\.env`; the steps are in `tools\batch\README.md`. **Set the cookie yourself.** Never paste it into the chat, and Claude is told never to ask for it.

While recording: put SF6 on **CFN > Replays > Search > Keyword Search**, keep the mouse pointer off the game window, and leave the PC alone. Without OBS, ask for "capture only" (`--no-obs`).

Replays stay playable by ID until the next game patch. Buckler only lists your last 100, so pull and record regularly, or keep the IDs.

## 6. Your first review

In Claude Code, in the coaching folder:
> review my last set

Claude writes a **blind prediction** first (before looking at the result), runs the analyzer on the captures, adds the set to `history\sf6.db` and replies with a Quick review (sets you won) or a Full one (sets you lost). Ask for "Full review" or "Quick review" to choose.

Every reviewed set goes into your database, so the more you review, the better the comparisons in step 8.

## 7. Local MCP server (Docker) on your own data

This runs the same MCP server as the site, over your own `sf6.db`, inside Docker. Same tools, same measurements, so your numbers and the site's are comparable.

**7.1 Build the image** (once, and again when SHOTOKAN updates):
```powershell
cd D:\
git clone https://github.com/shotokan-sf6/web shotokan-web
cd shotokan-web
docker build -f docker/Dockerfile -t ghcr.io/shotokan-sf6/web .
```

**7.2 Build a snapshot of your data** into a Docker volume. Rerun this after you review new sets:
```powershell
docker run --rm -v "D:\SF6-Coaching\history:/src:ro" -v shotokan-local:/data ghcr.io/shotokan-sf6/web publish --source /src/sf6.db --out /data
```

**7.3 Add it to Claude Code:**
```powershell
claude mcp add shotokan-local -- docker run -i --rm -v shotokan-local:/data:ro ghcr.io/shotokan-sf6/web mcp-stdio
```
It needs no token: a stdio server can only be reached by the client that started it.

## 8. The site's MCP server (remote)

Ask the site owner for a token (it starts with `shk_`). Add the server **in your own terminal**, not inside a Claude chat, so the token never ends up in a conversation log:
```powershell
claude mcp add --transport http shotokan https://shotokan.hogberg.dev/mcp --header "Authorization: Bearer shk_YOUR_TOKEN"
```
Check both servers:
```powershell
claude mcp list
```
Both `shotokan` and `shotokan-local` should say **Connected**. If Claude Code was already open, type `/mcp` and reconnect them (or restart it).

To see your token again later, run `claude mcp get shotokan` in your terminal. If a token leaks (pasted in a chat, a screenshot, a public file), tell the site owner: it gets revoked and replaced.

## 9. Asking questions

Both servers have the same tool names, so **say which server to use**: `shotokan-local` for your own numbers, `shotokan` for the site's players and baselines.

Quick test:
> Call site_info on shotokan and on shotokan-local.

Each answer names its snapshot and counts sets. Then try:
- "Using **shotokan-local**, compare my last 10 sets with my own earlier sets (compare_to_baseline)."
- "Using **shotokan-local**, get my player_stats on Cammy for the last 15 sets. Then get **group_stats** for notables on Cammy from **shotokan**, and tell me where I differ."
- "From **shotokan-local**: my anti-air rate, lethal conversion and decision presses by situation in my last 10 games, against my usual numbers."
- "On **shotokan**: what do winners do that losers don't (winning_traits)?"
- "On **shotokan**: how does this opponent play (search_players, then get_player)?" before a set.

Reading the answers:
- Every answer says how many sets and rounds it rests on. Small windows (a few sets) are hints, not proof.
- `compare_to_baseline` flags a change only when it's bigger than a window that size usually shows.
- Rates are per round unless the name ends in `_pct`.
- Some things are measured (hits, damage, frame counts) and some are approximate (whiff-punish reach). Good answers say "likely" where the data can't prove a point.

The web repo's [MCP guide](https://github.com/shotokan-sf6/web/blob/main/docs/mcp-guide.md) lists every tool and more example questions.

## 10. Keeping it up to date

| What | How | When |
|---|---|---|
| Plugin (skills and tools) | `/plugin marketplace update shotokan-sf6`, then `/plugin update shotokan` (or reinstall) | When SHOTOKAN announces changes |
| Docker image | `git pull` in `shotokan-web`, then the `docker build` from 7.1 | Same time as the plugin, so both sides measure the same way |
| Your local snapshot | The `docker run ... publish` from 7.2 | After every batch of reviews |
| Capture scripts | Copy the plugin's `mods\autorun\*.lua` into the game again | When the plugin's mods change, or after a game patch breaks capture |

A metric that shows up on one server but not the other usually means the versions differ: update both.

## 11. Rules of the road

- The site's data is about **real players** (names, habits, leaks). It's shared with you by invitation to improve your own play and to prepare for opponents. Don't post it publicly, and keep anything you share respectful.
- Don't share your token or the data with people who weren't invited; send them to the site owner instead.
- The site's MCP server is **read-only**: nothing you ask changes it. Requests are logged with your token's name.
- Keep secrets out of chats: your token, your Buckler cookie, your OBS WebSocket password. They go in config files you edit yourself.

## Troubleshooting

| Problem | Fix |
|---|---|
| No capture file after a replay | REFramework not loaded (no menu on Insert), or `capture_replay.lua` not in `reframework\autorun\`. Use "Reset scripts" in the REFramework menu. |
| `claude mcp list` shows `shotokan-local` failed | Docker Desktop isn't running, or the image wasn't built (7.1). |
| `shotokan` shows 401 / failed | Token wrong, expired or revoked: ask for a new one and re-add the server. |
| Local answers miss your newest sets | Rebuild the snapshot (7.2). |
| Batch recording "No status from batch_replays.lua" | SF6 isn't running with the script loaded, or the game is on the wrong screen. |
| `pip` not recognised | Use `py -m pip ...`. |
