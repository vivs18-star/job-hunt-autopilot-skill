# Job Hunt Autopilot — Antigravity Skill

An open-source, customizable **Antigravity Skill** that turns your AI assistant into an honest, rule-based job-search autopilot across **LinkedIn, Instahyre, Switchly, Gmail**, and more.

## Features
- **Custom User Profile (`CANDIDATE_PROFILE.md`):** Configure your own work mode (Remote/WFH/Hybrid), minimum salary (`8+ LPA`, `$80k+`, etc.), notice period/LWD, verified skills allowlist, and strict skip list.
- **Zero Fabrication:** Inspects full job descriptions before applying and skips roles requiring unverified skills or higher experience.
- **Safe & Transparent:** Pauses automatically on login walls, CAPTCHAs, payment gates, or custom essays.
- **Duplicate Prevention:** Logs every verified submission to `APPLIED_JOBS_TRACKER.md`.
- **Autopilot Scheduling:** Works with Antigravity's `/schedule` for daily/twice-daily automated scans and Gmail triage.

## Installation

### Global Skill (All Workspaces)
```bash
git clone https://github.com/vivs18-star/job-hunt-autopilot-skill.git ~/.gemini/antigravity/skills/job-hunt-autopilot
```

### Project-Local Skill
```bash
git clone https://github.com/vivs18-star/job-hunt-autopilot-skill.git .agent/skills/job-hunt-autopilot
```

## Quick Start
1. Copy `templates/CANDIDATE_PROFILE.example.md` to your local `job-applications/CANDIDATE_PROFILE.md` and fill in your own details.
2. Copy `templates/APPLIED_JOBS_TRACKER.example.md` to `job-applications/APPLIED_JOBS_TRACKER.md`.
3. Ask Antigravity:
   > *"Use `job-hunt-autopilot` with my `CANDIDATE_PROFILE.md` to check Gmail and apply to matching Remote jobs."*
4. *(Optional)* Run `/schedule` to automate it twice daily (e.g., `0 10,18 * * *`).

## License
MIT
