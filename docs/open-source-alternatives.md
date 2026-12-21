# 9 open-source alternatives to paid subscriptions — verified

From a 30 Nov 2026 Instagram reel by [@yurigambogi.ia](https://www.instagram.com/yurigambogi.ia)
("PARE DE PAGAR 9 ASSINATURAS que têm versão grátis no GitHub", claimed saving
~R$1,190/month). Each repo below was checked on GitHub on 20 Dec 2026:
existence, stars (approx., that date) and licence. This is a reference doc,
not a skill, and none of these tools is vendored here.

**Read the caveats first.** "Free on GitHub" ≠ "free hosted service". Most of
these you install/self-host yourself, several need a GPU or a paid data API
behind them, and AGPL/GPL licences restrict offering a modified version as a
network service. The reel's prices are the paid tools' list prices, not a
guaranteed saving.

| Paid tool (reel price) | Open-source alternative | Stars ~20 Dec 2026 | Licence | Caveats |
|---|---|---|---|---|
| Higgsfield (US$15/mo) | [wide-trace/open-higgsfield](https://github.com/wide-trace/open-higgsfield) — image/video generation studio | 11.8k | **None declared** in repo metadata | No licence = no reuse rights by default; treat as source-available, check repo before commercial use. Generation still needs models/GPU or paid APIs behind it. |
| ElevenLabs (US$5/mo) | [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) — local voice cloning/design, dubbing, dictation, transcription | 131.6k | AGPL-3.0 | Fully local per repo description; voice quality/GPU needs vary by engine. AGPL obligations if offered as a service. Only clone voices you have rights/consent for. |
| Semrush (US$117.33/mo) | [every-app/open-seo](https://github.com/every-app/open-seo) — SEO alternative to Semrush/Ahrefs | 31.1k | MIT | Keyword/SERP data has to come from somewhere — expect a paid data provider (e.g. DataForSEO) for real data; the app being MIT does not make the data free. |
| Notion (US$10/mo) | [AppFlowy-IO/AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) — collaborative workspace, Notion alternative | 80.7k | AGPL-3.0 | Self-host/cloud tiers differ; AGPL for the open-source edition. Migration from Notion is not 1:1. |
| Wispr Flow (US$12/mo) | [Openwhispr/openwhispr](https://github.com/Openwhispr/openwhispr) — voice-to-text dictation, local Parakeet/Whisper or cloud BYOK | 13.8k | MIT | Local models need decent hardware; cloud mode is bring-your-own-key (you pay the API). |
| Asana (US$10.99/mo) | [opf/openproject](https://github.com/opf/openproject) — project management (more Jira-like than Asana) | 18.5k | GPL-3.0 | Self-hosting/ops overhead; some features are in paid editions. Heavier than Asana for small teams. |
| Calendly (US$10/mo) | [calcom/cal.com](https://github.com/calcom/cal.com) → now **calcom/cal.diy** | ~50k (inherited) | MIT (Cal.diy community edition) | **Changed Apr 2026:** production Cal.com went closed-source; the public repo became Cal.diy, a feature-reduced community edition (no Teams/Orgs/Workflows/SSO) whose README recommends personal, non-production use. Verify current state before relying on it commercially. |
| Intercom (US$19/mo) | [chatwoot/chatwoot](https://github.com/chatwoot/chatwoot) — live chat / omni-channel support desk | 41.7k | Custom / NOASSERTION in metadata (check repo LICENSE; historically MIT core + enterprise directory) | Self-hosting, email/WhatsApp channel costs and enterprise features may be paid. Confirm licence files in repo before embedding. |
| Loom (US$18/mo) | [CapSoftware/Cap](https://github.com/CapSoftware/Cap) — screen recording, Loom alternative | 26.9k | Custom / NOASSERTION in metadata (check repo LICENSE) | Hosted sharing/storage may be paid; self-hosting needed for full control. Confirm licence files in repo before embedding. |

## Rule from the reel (the useful part)

Before subscribing to anything, search GitHub for `<tool name> open source`.
Then check, in this order: licence, last activity, what it actually costs to
run (GPU, hosting, data/API keys), and whether the free edition is the real
product or a reduced community edition — Cal.diy above is the cautionary tale.

## Verification notes

- Stars/licences above come from GitHub repository metadata on 20 Dec 2026,
  except Cal.com/Cal.diy, where the repo rename made the API lookup fail and
  the Apr 2026 split was confirmed from secondary sources describing the
  upstream README — re-check [calcom/cal.diy](https://github.com/calcom/cal.diy)
  directly before use.
- `NOASSERTION` means GitHub could not map the licence to a standard SPDX id;
  it does not mean "no licence". Read the LICENSE file in the repo.
- No code from these repos was copied into this collection; this doc only
  links to them.
