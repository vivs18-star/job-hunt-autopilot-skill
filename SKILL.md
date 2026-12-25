---
name: job-hunt-autopilot
description: Automated, honest multi-portal job search assistant for Antigravity. Reads a user's custom candidate profile, matches Remote/WFH/local roles against verified skills and salary rules, applies on portals (LinkedIn Easy Apply, Instahyre, Switchly, Gmail), avoids duplicates via a tracker, and supports recurring /schedule runs.
---

# Job Hunt Autopilot

An honest, customizable job-search and application skill for Google Antigravity. It never fabricates unverified skills, never bypasses CAPTCHAs or login walls, and tracks every verified submission in a local Markdown tracker.

## 1. First-Time Setup (User Custom Info)

Before applying to any role, check if `CANDIDATE_PROFILE.md` and `APPLIED_JOBS_TRACKER.md` exist in the user's job-search folder (e.g. `./job-applications/`).

If `CANDIDATE_PROFILE.md` does not exist, **ask the user** for their details (or help them create it from `templates/CANDIDATE_PROFILE.example.md`):
- **Identity:** Full Name, Email, Phone, Current City/Country
- **Preferences:** Work Mode (`100% Remote / WFH`, `Hybrid`, or specific cities), Target Roles, Min Compensation (e.g., `8+ LPA` or `$80k+`), Experience Range (`min–max` years), Notice Period / Official Last Working Day (LWD)
- **Verified Skills (Allowlist):** Exact frameworks, languages, databases, and cloud tools the user has actually used in production
- **Strict Skip List (Blocklist):** Technologies or conditions to auto-skip (e.g., `Java`, `C#`, `Go`, `5+ yrs`, `Relocation required`)
- **Links & Resume:** LinkedIn, GitHub, Portfolio URLs, and local path to tailored 1-page ATS PDF resume(s)

**Never proceed without a verified skill allowlist and explicit user permission to submit applications.**

## 2. Application Workflow

On each manual run or scheduled `/schedule` run:

1. **Load Rules & History:** Read `CANDIDATE_PROFILE.md` and `APPLIED_JOBS_TRACKER.md` to enforce all filters and prevent duplicate applications.
2. **Check Email (`gmail` CLI, if connected):**
   - Search inbox for recruiter replies, interview invites, assessment links, and OTPs.
   - Surface actionable replies immediately; optionally archive receipts/digests and trash obvious promos.
3. **Scan & Apply Across Portals (Browser Subagent):**
   - Inspect each job description *before* applying:
     - Verify work mode matches user preference (e.g. `100% Remote / WFH`).
     - Verify required experience fits within the user's range.
     - Verify required skills are in the user's **Verified Skills** list (skip if any strictly required skill is unverified or on the **Strict Skip List**).
     - Verify compensation meets the user's minimum threshold (when listed).
   - **Pause & Ask User** only on: login walls (`AUTH_REQUIRED`), CAPTCHAs/bot checks, payment gates, or unanswerable custom essay questions.
   - Verify confirmation (`Application submitted`, `Application sent!`, or email sent) before logging.
4. **Update Tracker & Report:**
   - Append every verified submission (Date, Company, Role, Portal, Mode, Status, URL) to `APPLIED_JOBS_TRACKER.md`.
   - Report a concise summary of recruiter messages, submitted applications, and any items needing user action.

## 3. Recurring Automation (`/schedule`)

Recommend the user set up a recurring `/schedule` (e.g., `0 10,18 * * *` for 10:00 AM & 6:00 PM daily) pointing to this skill and their `CANDIDATE_PROFILE.md` + `APPLIED_JOBS_TRACKER.md` so job discovery, inbox triage, and clean applications run automatically.
