<p align="center"><img src="assets/hero.svg" alt="Meta Ads Autopilot: Facebook and Instagram ads where the creative does the targeting" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/skills-9-0B0B14?style=for-the-badge&labelColor=1a1a2e"> <img src="https://img.shields.io/badge/version-0.5.3-0B0B14?style=for-the-badge&labelColor=1a1a2e"> <img src="https://img.shields.io/badge/license-MIT-0B0B14?style=for-the-badge&labelColor=1a1a2e"> <a href="https://runable.com"><img src="https://img.shields.io/badge/best_on-Runable-6D28D9?style=for-the-badge&labelColor=1a1a2e"></a></p>

<h3 align="center">Facebook and Instagram ads where the creative does the targeting.</h3>
<p align="center">Skills that make the call, show the number behind it,<br>and never publish, send or spend without a person.</p>

<p align="center"><a href="#-install-in-10-seconds"><b>Install</b></a> &nbsp;·&nbsp; <a href="#the-skills"><b>Skills</b></a> &nbsp;·&nbsp; <a href="#see-what-you-get"><b>Sample output</b></a> &nbsp;·&nbsp; <a href="#run-it-on-runable"><b>Runable</b></a> &nbsp;·&nbsp; <a href="#-all-packs"><b>All packs</b></a></p>

<br>

## ⚡ Install in 10 seconds

```bash
npx skills add chetnaio/meta-ads-autopilot
```

<table>
<tr><td>🟣 <b>Runable</b></td><td>Say <i>"install the skills from github.com/chetnaio/meta-ads-autopilot"</i> in any chat. They're saved to your account and used everywhere.</td></tr>
<tr><td>🟠 <b>Claude Code</b></td><td><code>/plugin marketplace add chetnaio/meta-ads-autopilot</code> then <code>/plugin install meta-ads-autopilot</code></td></tr>
<tr><td>⚪ <b>Cursor · Codex · Gemini CLI</b></td><td><code>npx skills add chetnaio/meta-ads-autopilot</code>, or copy a folder from <code>skills/</code></td></tr>
</table>

> [!TIP]
> Start with `brand-context`. It writes `./brand/` once and every other skill reads it, so you never explain your product twice.

<br>

<a id="the-skills"></a>
<img src="assets/h-the-skills.svg" width="100%" alt="The skills">

<p align="center"><a href="skills/marketing-ground-rules/SKILL.md"><img src="assets/cards/marketing-ground-rules.svg" width="49%" alt="marketing-ground-rules: Shared rules: claim gate, data labels, count only what you saw, nothing goes live without a person, dated facts"></a> <a href="skills/brand-context/SKILL.md"><img src="assets/cards/brand-context.svg" width="49%" alt="brand-context: Start here. Writes ./brand/ (product, buyer words, voice, proof, competitors) that every other skill reads"></a></p>
<p align="center"><a href="skills/meta-ads-audit/SKILL.md"><img src="assets/cards/meta-ads-audit.svg" width="49%" alt="meta-ads-audit: Pixel and CAPI first, then creative diversity, fragmentation, learning phase and signal"></a> <a href="skills/meta-ads-campaign-build/SKILL.md"><img src="assets/cards/meta-ads-campaign-build.svg" width="49%" alt="meta-ads-campaign-build: A Facebook and Instagram setup that exits learning: broad targeting, 3+ concepts, names, UTMs"></a></p>
<p align="center"><a href="skills/ad-testing-matrix/SKILL.md"><img src="assets/cards/ad-testing-matrix.svg" width="49%" alt="ad-testing-matrix: 4 hooks × 3 formats = 12 named cells, an honest budget check and a results review"></a> <a href="skills/creative-fatigue-check/SKILL.md"><img src="assets/cards/creative-fatigue-check.svg" width="49%" alt="creative-fatigue-check: Which ads are wearing out, what replaces them, and how many new ads the budget can judge"></a></p>
<p align="center"><a href="skills/competitor-ad-recon/SKILL.md"><img src="assets/cards/competitor-ad-recon.svg" width="49%" alt="competitor-ad-recon: Ad libraries read properly: long runners, angle and format maps, a hook bank and gaps"></a> <a href="skills/cpa-spike-diagnosis/SKILL.md"><img src="assets/cards/cpa-spike-diagnosis.svg" width="49%" alt="cpa-spike-diagnosis: &quot;CPA went up&quot;: splits the rise into CPM, CTR and CVR with shares that add to 100%"></a></p>
<p align="center"><a href="skills/ad-copy-variants/SKILL.md"><img src="assets/cards/ad-copy-variants.svg" width="49%" alt="ad-copy-variants: RSA, Meta, LinkedIn and X copy, one change per variant, inside character limits"></a></p>

<details>
<summary><b>🧮 5 scripts do the maths</b>, plain Python with nothing to install</summary>

<br>

| Script | Does |
|---|---|
| `scripts/budget_math.py` | How many ads or cells a budget can actually judge |
| `scripts/cpa_split.py` | CPA change split into CPM, CTR and CVR |
| `scripts/fatigue.py` | Flags fatiguing ads from a daily CSV export |
| `scripts/char_check.py` | Ad copy character limits per platform |
| `scripts/claim_check.py` | Opens every linked source in a draft and checks the quote and numbers are really there |

</details>

<br>

<a id="see-what-you-get"></a>
<img src="assets/h-see-what-you-get.svg" width="100%" alt="See what you get">

```markdown
## Creative fatigue · 14 live ads · 21 Nov 2026

The read: 4 ads are fatiguing and hold 52% of spend. Replace them with 6 new cells.

| Ad | Freq 7d | CTR vs week 1 | CPA vs target | Call |
|---|---|---|---|---|
| T1B_9x16_v1 | 3.8 | −41% | 1.6× | 🔴 refresh |
| T3A_4x5_v2 | 2.1 | −8% | 0.9× | 🟢 scale |
| T2C_9x16_v1 | 3.1 | −27% | 1.3× | 🟡 watch |

Budget check: ₹8,000/day can judge 6 new ads, not 12.
```

**Say this to your agent:**

| | |
|:-:|---|
| 1 | *Audit my Meta account from this Ads Manager export* |
| 2 | *Build a 12-ad test matrix for the angle 'a deck in 2 minutes'* |
| 3 | *Which of my live ads are fatiguing, and what should replace them?* |
| 4 | *What have Gamma and Canva been running longest in the Meta Ad Library?* |

<br>

<a id="run-it-on-runable"></a>
<img src="assets/h-run-it-on-runable.svg" width="100%" alt="Run it on Runable">

<p align="center"><a href="https://runable.com"><img src="assets/runable.svg" width="100%" alt="Best on Runable: every top model, 3,000+ plugins, a real browser, ad launches, creative and schedules"></a></p>

The skills work in any agent. On [Runable](https://runable.com) they go further: it reads your live ad accounts, checks real AI answers in a browser, launches the campaign it planned, makes the creative straight from the test matrix, and re-runs the monitors every week without you asking.

<br>

<img src="assets/h-how-they-think.svg" width="100%" alt="How they think">

| | Rule | In practice |
|:-:|---|---|
| 🎯 | **Decide, don't list** | Every skill ends with one read and one move, not 40 best practices |
| 🏷️ | **Every number is labelled** | `OBSERVED` from your data · `ESTIMATED` from a tool · `MODEL KNOWLEDGE` unverified |
| 📅 | **Facts expire** | Platform facts carry a `checked` date and a `good-for` window, and stale ones get refreshed first |
| ✋ | **A person ships it** | Campaigns built paused, posts as drafts, fixes proposed. Nothing goes live alone |
| 📁 | **Files, not chat** | Output lands in `./campaigns/` and `./brand/` so the next skill builds on it |

<br>

## 🧩 All packs

<table><tr><td align="center" width="33%"><a href="https://github.com/chetnaio/one-person-marketing-team"><b>🧩 one-person-marketing-team</b></a><br><sub>Everything, 32 skills</sub></td><td align="center" width="33%"><a href="https://github.com/chetnaio/get-cited-by-chatgpt"><b>🤖 get-cited-by-chatgpt</b></a><br><sub>Get named and cited by ChatGPT, Perplexity, Gemini and AI Overviews</sub></td><td align="center" width="33%"><a href="https://github.com/chetnaio/outrank-anyone"><b>🗺️ outrank-anyone</b></a><br><sub>Keyword plans, briefs, programmatic pages and technical checks that make a decision</sub></td></tr><tr><td align="center" width="33%"><a href="https://github.com/chetnaio/google-ads-autopilot"><b>🔎 google-ads-autopilot</b></a><br><sub>Audit, mine search terms, diagnose CPA and build campaigns that can learn</sub></td><td align="center" width="33%"><a href="https://github.com/chetnaio/meta-ads-autopilot"><b>📱 meta-ads-autopilot</b></a><br><sub>Facebook and Instagram ads where the creative does the targeting</sub><br><sub><b>← you are here</b></sub></td><td align="center" width="33%"><a href="https://github.com/chetnaio/fix-my-landing-page"><b>⚖️ fix-my-landing-page</b></a><br><sub>Positioning, landing pages, A/B maths and posts that earn the click</sub></td></tr><tr><td align="center" width="33%"><a href="https://github.com/chetnaio/pipeline-on-autopilot"><b>🧲 pipeline-on-autopilot</b></a><br><sub>Signal-based outbound, DMs, tracking, attribution and the stack that moves leads</sub></td></tr></table>

## 🔄 Updating

This pack is built from [one-person-marketing-team](https://github.com/chetnaio/one-person-marketing-team), so changes land there first. I use these on real work every week. When one gets something wrong, I fix it, bump its `version`, add a changelog line and commit as `skill-name: what changed`. ⭐ Star or watch to get updates.

<br>

<p align="center"><sub>Made by <a href="https://github.com/chetnaio"><b>Chetna Sharma</b></a> · MIT License</sub></p>
