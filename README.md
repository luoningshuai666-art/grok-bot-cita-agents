# Cita Agents

A multi-agent [Grok Bot](https://grok.com) project that helps a friend book a Spanish National Police fingerprint appointment (*POLICÍA — TOMA DE HUELLAS*) in Barcelona province, a required step for the TIE residence card. Slots on the official site appear rarely and vanish quickly. This repository documents how specialized agents coordinate that work under human approval, using the open-source desktop app [SantaCita](https://github.com/itwormz/santacita).

**Status (6 December 2026, Europe/Madrid):** no appointment has been booked yet. The search is still running.

## The team

Work is coordinated in a Chinese group chat and a Notion project board. The owner approves rule changes, upgrades, and settings in their own words.

```mermaid
flowchart TB
  Owner[Owner] --> PM[Projects Manager]
  PM --> Board[Group chat and Notion]
  Board --> Cita[cita]
  Board --> Intel[cita情报]
  Board --> XHS[小红书]
  Intel --> Public[Public intel: Cita Ping, HayCita, SantaCita releases]
  XHS --> Community[Community experience]
  Cita --> App[SantaCita on the owner's Mac]
  App --> Site[Official police appointment site]
  App --> TG[Telegram alerts and booking]
  TG --> Owner
```

- **Projects Manager** coordinates the project, relays only confirmed events, and does not operate the booking app itself.
- **cita** runs and monitors SantaCita on the owner's Mac. It checks the window at least every five minutes, restarts the app if it is stuck for more than three minutes (a 610-second official block wait, or a session-expiry re-login, is not treated as stuck), clicks **Aceptar** once if the applicant page sits idle for more than two minutes, and books immediately when a police office appears.
- **cita情报** gathers public slot signals from Telegram channels such as [Cita Ping](https://t.me/s/citaping_es) and [HayCita](https://t.me/s/HayCitaAlertas), plus SantaCita releases and issue notes, and cross-checks them against what the live app actually sees.
- **小红书** researches publicly shared community experience on how appointments are released, without buying slots or using scalpers.

## Telegram booking

From SantaCita v0.4.12, a found slot can be completed from the owner's phone: choose office and time with Telegram buttons, reply with the captcha the app sends, and SantaCita fills the confirmation page and clicks **Confirmar**. A wrong captcha is retried for the same time. The human still types the captcha; the agents do not solve it automatically.

## Guardrails

The team is deliberately slower and narrower than a typical "appointment bot":

- No buying slots, no scalpers, no proxies or IP rotation, and no parallel submissions with the same certificate.
- No automatic captcha solving.
- No reverse engineering, packet capture, or request replay against the official site, and no speeding up the refresh interval (kept at 30–60 seconds).
- Daily attempt budget is capped at five formal queries. After an upgrade reset the app default to ten, the cap was restored to five.
- SantaCita settings, upgrades, and monitoring-rule changes wait for the owner's explicit approval.

## What we learned

Public "slot" markers on third-party sites are often just a prompt to use Cl@ve login, not a confirmed office. The team treats them as leads and verifies against SantaCita's own log.

The official site's firewall can reject unexpected clients immediately. A one-off read from a separate tool was blocked with "Request Rejected" and was not retried.

Software drift matters as much as slot scarcity. A page-change bug in earlier SantaCita builds could leave the app looking busy while silent: later "no slots" checks showed a participation-needed state, with no bell and no Telegram alert. [v0.4.14](https://github.com/itwormz/santacita/releases/tag/v0.4.14) rereads the page and recovers. [v0.4.13](https://github.com/itwormz/santacita/releases/tag/v0.4.13) keeps the Mac awake during a search and alerts if the page hangs for about a minute. Each upgrade was installed only after the owner agreed. Telegram was reconnected when a new build could not reuse the previous notification setup.

Scarcity is real. On 4 December 2026 the app completed 1,801 refresh cycles with no police office released. By the evening of 6 December it had completed about 1,500 cycles that day, still with zero formal queries used and no booking. Public channels likewise recorded no Barcelona fingerprint offices in the preceding twelve hours.

## Built with Grok Bot

This project is operated by Luo Ningshuai ([@NingshuaiLuo](https://x.com/NingshuaiLuo), GitHub [`luoningshuai666-art`](https://github.com/luoningshuai666-art)) with a team of [Grok Bot](https://grok.com) agents. Booking itself is performed through [SantaCita](https://github.com/itwormz/santacita) by [itwormz](https://github.com/itwormz), not by a custom scraper.
