# TMG Build Status — LOCKED 2026-11-16

## DONE
- [x] TMG-IP-GUARD.md — 3093 bytes, both repos, Authority #0 in AGENTS.md
- [x] TMG-BRIEF.md — 2296 bytes, both repos, 1-page spec for TMG
- [x] KB/ — 15 files, fully filled, zero placeholders
- [x] 8 Agent Specs in KB — Foundry Setter, Foundry Community, Academy Assistant, Academy Community, Freedom Partners, NestMatch, DonaldMaycott, Publishing
- [x] 8 n8n Workflows — Guard-checked, KB-linked
- [x] policy_service.py — ip_guard_check() TESTED LIVE: blocks prompt/workflow, allows good output
- [x] AGENTS.md — Guard is Authority #0, missing tmg-mission-control-runtime noted, no dangling ref

## LEFT — When Ready
- [ ] Real Foundry pricing tiers in KB/01_TMG_OFFERS/foundry_offers.md — Setter currently books Donald for pricing
- [ ] Live test call through Foundry Setter — voice + text
- [ ] Wire routing in realtime_orchestrator.py — map below is ready to implement
- [ ] Fill Academy real curriculum + Freedom Partners real comp (when approved)

## Routing Map — For realtime_orchestrator.py
- Foundry sales call/chat -> wf_foundry_setter.json + KB foundry_offers.md
- Academy sales -> wf_academy_assistant.json + KB academy_offers.md
- Foundry community -> wf_foundry_community.json + KB foundry_community_faq.md
- Academy community -> wf_academy_community.json + KB academy_community_faq.md
- Freedom Partners -> wf_freedom_partners.json + KB freedom_partners.md
- NestMatch -> wf_nestmatch.json + KB nestmatch.md
- DonaldMaycott real estate -> wf_donaldmaycott_setter.json + KB donaldmaycott_real_estate.md
- Publishing -> wf_publishing.json + KB publishing.md
- Fallback / IP asked 2x / angry / legal -> wf_transfer_to_human.json + escalate to Donald
- Booking -> wf_schedule_callback.json

## Rule
TMG IP GUARD: Output Only, No Exposure. No IP in KB. No prompt/code/workflow/KB to client/student/partner. See TMG-IP-GUARD.md.
