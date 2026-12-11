<a href="https://robbyczesany.com"><img src="assets/banner.svg" width="100%" alt="Robby Czesany · Agentic engineer in Graz, Austria"></a>

I build **[pocket-ui](https://pocketui.xyz)** and tools for **[Hermes Agent](https://github.com/NousResearch/hermes-agent)**. I also make **[Activity+](https://activityplus.xyz)** to find out which app slowed down my Mac or kept my phone awake.

[My website](https://robbyczesany.com) · [30-second reel](https://robbyczesany.com/#reel) · [Email me](mailto:robby@robbyczesany.com)

<p align="center">
  <a href="https://pocketui.xyz/try"><img width="49%" src="assets/pocket-ui-shelf-080.webp" alt="Try pocket-ui in your browser. The TrimUI Brick shelf shows Breath of Fire II and the spines of other Super Nintendo games."></a>
  <a href="https://hermesui.xyz"><img width="49%" src="assets/hermes-approval.webp" alt="Explore Hermes UI+. An approval card on a phone shows a command, its purpose and the options to allow or deny it."></a>
</p>

## [pocket-ui](https://github.com/robbyczgw-cla/pocket-ui)

Pick a game from the shelf, press **A** and carry on where you left off. I built a retro handheld OS with its own player so the same pause menu works from Game Boy to GameCube. It runs on **20+ handhelds**, with a separate app for Android.

[Try the browser demo](https://pocketui.xyz/try) · [Find your handheld](https://pocketui.xyz/install) · [Latest release](https://github.com/robbyczgw-cla/pocket-ui/releases/latest)

<details>
<summary>Inside the shelf</summary>

- Pull out a box to see the back cover or flip through the manual. ScreenScraper supplies the artwork, labels and spines.
- Send games from your phone with a QR code. With RomM, you can start on one handheld and continue on another.
- Updates over Wi-Fi keep your games and saves. No account or ads. You can [turn off the anonymous device count](https://pocketui.xyz/legal#app-online).

Written in Rust and released under GPLv2.

</details>

## Tools for Hermes Agent

- **[Web Search Plus](https://websearchplus.xyz)** returns the original links and cleaned page text. Follow a claim back to the exact page the agent read.
- **[Hermes UI+](https://hermesui.xyz)** connects to your own Hermes server. Compare options or approve the next command from your phone, browser or desktop.
- **[HUI+ Cards](https://github.com/robbyczgw-cla/hermes-ui-cards)** lets Hermes ask a question with an interactive card. Tap an answer to send it as your next message. Clients without cards get plain text.

<details>
<summary>Install the Hermes plugins or run Web Search Plus over MCP</summary>

For Hermes Agent, install either plugin from the terminal.

```bash
hermes plugins install web-search-plus --enable
hermes plugins install robbyczgw-cla/hermes-ui-cards --enable
```

HUI+ Cards needs Hermes 0.22.6 or newer. For an MCP client, run the standalone search server.

```bash
uvx --from web-search-plus-mcp==5.1.9 web-search-plus-mcp
```

[Search source](https://github.com/robbyczgw-cla/hermes-web-search-plus) · [HUI+ source](https://github.com/robbyczgw-cla/hermes-ui-plus) · [MCP](https://github.com/robbyczgw-cla/web-search-plus-mcp) · [OpenClaw](https://github.com/robbyczgw-cla/web-search-plus-plugin) · [NanoClaw](https://github.com/robbyczgw-cla/nanoclaw-web-search-plus)

</details>

## [Activity+](https://activityplus.xyz)

**[Mac](https://github.com/robbyczgw-cla/activity-plus)** keeps 30 days of history so you can trace a slowdown even after the app has quit. Check a sensor in the menu bar, open the browser dashboard or query the read-only MCP server. Works on Apple silicon and Intel.

```bash
brew install robbyczgw-cla/tap/activity-plus
```

**[Android](https://github.com/robbyczgw-cla/activity-plus-android)** shows which apps drained your battery or woke you up. Match a spike in the chart to an update, a crash or a hot phone. The app needs no internet permission.

[Watch the film](https://activityplus.xyz/assets/video/activityplus-trailer.mp4) · [Mac releases](https://github.com/robbyczgw-cla/activity-plus/releases) · [Android releases](https://github.com/robbyczgw-cla/activity-plus-android/releases)

## Agent skills

| Skill | What it does |
| :-- | :-- |
| [lucid-dreamer](https://clawhub.ai/robbyczgw-cla/lucid-dreamer) | Reviews agent memory overnight and proposes edits for you to approve. |
| [skillminer](https://clawhub.ai/robbyczgw-cla/skillminer) | Spots recurring tasks and drafts a reusable skill for review. |
| [topic-monitor](https://clawhub.ai/robbyczgw-cla/topic-monitor) | Checks topics on a schedule and ranks what it finds. |
| [roundtable](https://clawhub.ai/robbyczgw-cla/roundtable) | Runs three agents in parallel and has them question each other’s answers. |

[Personas](https://github.com/robbyczgw-cla/clawdbot-personas) · [Agent Chronicle](https://clawhub.ai/robbyczgw-cla/agent-chronicle) · [OpenCami](https://github.com/robbyczgw-cla/opencami)

<details>
<summary>Contributions and project numbers</summary>

- Web Search Plus is in the [Hermes plugin catalog](https://hermes-agent.nousresearch.com/docs/plugins). I also co-authored a [prompt cache fix](https://github.com/NousResearch/hermes-plugin-claude-subscription-directsdk/commit/d032bed) for the Claude subscription plugin.
- My 19 merged PRs in OpenClaw core cover Telegram, Discord, sessions, formatting and OpenRouter.
- You can find my skills in [DigitalOcean’s OpenClaw guide](https://www.digitalocean.com/resources/articles/what-are-openclaw-skills), [awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) and [awesome-hermes-agent](https://github.com/0xNyk/awesome-hermes-agent).

As of 9 December 2026, [Web Search Plus](https://github.com/robbyczgw-cla/hermes-web-search-plus) had **453 GitHub stars** and my skills had **95k+ downloads on ClawHub**.

</details>

---

I’m based in Graz, Austria, and open to work on agent infrastructure. [robby@robbyczesany.com](mailto:robby@robbyczesany.com)
