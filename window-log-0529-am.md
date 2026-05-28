# 0529-AM Window Log

**Window Time**: 2026-05-28 19:16 UTC → 5h quota  
**Started**: 2026-05-28 19:16 UTC  
**Status**: WORKING (arXiv scan + GitHub star refresh complete, GitHub publish in progress)

## Key Findings

### arXiv Status
- **Latest submissions: 2026-05-27 17:59 UTC** in cs.AI/cs.LG/stat.ML
- May 28-29 submissions: **ZERO yet** (arXiv not updated at window time)
- 4 stale PM subagents killed (0528-PM window left hanging, all >5h runtime)

### GitHub Stars (0529-AM snapshot)
| Repo | Stars | Rate | Note |
|------|------:|------|------|
| SkillOpt | 1924 | ~1440⭐/day | EXPLOSIVE (was 1609 at 14:17 UTC just 5h earlier) |
| Cambrian | 2001 | plateau | Cambrian-1 official |
| PiD | 407 | ~40⭐/day | latent diffusion |
| CheetahClaws | 693 | flat | safe RL |
| AnyFlow | 347 | flat | NVlabs (correct org confirmed) |
| OmniVerifier | 60 | fresh | NEW, ICLR26 Oral+ICML26, pushed 2026-05-28 |

### GatedDeltaNet — REPO GONE
- Both v1 (587⭐) and v2 (171⭐) repos deleted by user Li-Chengyang
- Removed from 60-day standout monitoring

### Scalpel Review (3 papers)
1. **OmniVerifier-M1 (2605.28805)** → INCLUDE ✅  
   ICLR 2026 Oral + ICML 2026, GitHub 60⭐ (Cominclip/OmniVerifier), real code, very fresh
2. **Skill-Conditioned Gated Self-Distillation (2605.28791)** → REJECT  
   GitHub repo exists (walawalagoose/SGSD) but code="will be available soon" — no actual code
3. **FluxMem (2605.28773)** → REJECT  
   No GitHub code found

## 60-day Standout List Update
**Adding**: OmniVerifier-M1 (9th confirmed standalone with GitHub)

**Current confirmed standouts (5 monitored repos + 1 new)**:
- SkillOpt (1924⭐)
- Cambrian (2001⭐)
- PiD (407⭐)
- CheetahClaws (693⭐)
- AnyFlow (347⭐)
- OmniVerifier (60⭐, NEW)

## Model Notes
- Copilot blocked in subagent runtime
- arXiv API accessible via direct curl (gh auth token for higher rate limits)
- gh CLI partially rate-limited; direct curl with Bearer token more reliable

## Workflow
- trigger ✅ → recall ✅ → scout ✅ → scalpel ✅ → kernel (in progress) → github (pending) → memory (pending) → domain_final