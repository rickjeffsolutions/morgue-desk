# MorgueDesk — Intake Workflow Guide
**Version:** 2.1.4 (last meaningful update was like March? check with Renata)
**Audience:** Intake staff, on-call attendants, transfer coordinators
**Status:** DRAFT — still waiting on legal to sign off on section 4, don't use that part yet

---

## Overview

This document covers the full intake process from the moment a decedent arrives at the facility through refrigeration assignment and chain-of-custody handoff. If you're reading this at 3am because something went wrong, scroll to [Section 6: Emergency Procedures](#section-6-emergency-procedures). If Tomasz sent you here, yes, this is the updated one.

The system of record is MorgueDesk. Paper forms are backup only. Do not treat paper as primary — that's how we lost the Hendricks case paperwork in February (JIRA-1142, still not resolved, don't ask).

---

## Section 1: Pre-Arrival Checklist

Before the transport vehicle arrives, the receiving attendant should:

1. Log into MorgueDesk and open **Intake → New Arrival**
2. Confirm a bay assignment is available (check the refrigeration dashboard — if it's showing red, call the on-call supervisor, not facilities)
3. Prepare the intake packet:
   - Body ID tag (x2 — one for the bag/shroud, one for the drawer)
   - Intake Form MD-7 (still paper, unfortunately — see JIRA-1088)
   - Chain of Custody Transfer Sheet (CoC-A)
   - Personal effects bag + tamper seal

> **Note:** If the deceased is arriving from a hospital, they should have a toe tag already. Do NOT remove it. Add ours alongside it. This caused an incident in December and Marta had to spend two days sorting it out.

---

## Section 2: Arrival and Initial Intake

### 2.1 Receiving the Transfer

When the transport team arrives:

1. Verify the transport team's credentials against the **Authorized Carrier List** in MorgueDesk (**Admin → Carriers**)
2. Do NOT accept transfer if the carrier is not on the list. Call the duty supervisor. This is non-negotiable — it's literally the law (§ 401.11 of the state mortuary code, check with legal if you care which state, we operate in four of them now apparently)
3. Check the body bag seal number against the transfer paperwork. If it doesn't match, stop and call Renata or the supervisor on duty. Document everything.
4. Have the transport agent sign the **Chain of Custody Transfer Sheet (CoC-A)** — both the paper copy AND log the handoff timestamp in MorgueDesk under **Intake → CoC Log**

### 2.2 Identity Verification

This step is critical. Do not rush it even if there's a queue.

- Cross-reference the decedent's name, date of birth, and case number against the incoming documentation
- If the case originated from a hospital or coroner's office, verify the case reference number matches what's in MorgueDesk
- Take photos of all identifying documentation and upload to the case file immediately (**Case → Documents → Upload**)

If there's ANY discrepancy in identity, the case goes into **HOLD** status immediately. Do not assign a bay. Do not proceed. Page the supervisor.

> TODO: ask Dmitri if there's a way to flag this automatically in the system — right now it's 100% manual and someone will forget eventually (#441)

### 2.3 Personal Effects Logging

All personal effects must be inventoried before the decedent moves to refrigeration:

1. Open **Case → Effects** in MorgueDesk
2. Photograph and log each item — jewelry, clothing, documents, devices, everything
3. Place items in a tamper-evident effects bag, note the seal number in the system
4. Store bag in the designated effects locker (locker assignments are in MorgueDesk under the case — don't just pick a random one like someone did last month)

Valuables (jewelry, cash, watches) require a second staff member to witness and co-sign both in the system and on the paper log. No exceptions. Yes, even at 2am. Yes, even if it's just a watch.

---

## Section 3: Refrigeration Assignment

### 3.1 Bay Selection

MorgueDesk assigns bays automatically based on capacity and case type. To confirm or override:

1. Go to **Intake → Bay Assignment**
2. The system will suggest an available bay — confirm it or select manually if needed
3. If you're manually overriding, you need a reason code. "It seemed fine" is not a reason code. Use the dropdown.

Bay priority rules (in order):
- Decomposition/extended cases → dedicated negative-pressure bays (B-7 through B-12)
- Bariatric → B-1 or B-2 only (capacity-rated, the others are NOT, please do not repeat the incident from August)
- Standard → any available A-series bay
- Pediatric → A-1 through A-3, always (this is policy, not a suggestion)

### 3.2 Physical Placement

- Two-person requirement for all transfers into refrigeration. Do not attempt solo. The system won't stop you but I will.
- Confirm the drawer label matches the MorgueDesk bay assignment before placing
- Scan the body tag barcode to confirm placement in the system (**Intake → Confirm Placement**)
- If the scanner isn't working, manual entry is allowed but flag it in the case notes and submit a ticket. The scanner has been "intermittently offline" since October — CR-2291, apparently no ETA, очень здорово.

### 3.3 Temperature Logging

The refrigeration units log automatically to MorgueDesk every 15 minutes. If you notice a unit showing out-of-range temps:

1. Do not move the decedent without supervisor approval
2. Flag the case in MorgueDesk (**Case → Alerts → Temperature Issue**)
3. Contact facilities AND the on-call supervisor simultaneously
4. Document the time you noticed the issue, the displayed temperature, and every action taken

---

## Section 4: Chain of Custody Documentation

> ⚠️ **DRAFT — Legal review pending as of 2026-06-14. Do not treat this section as final policy. Use existing paper procedures until further notice. Bekah is following up with the legal team apparently.**

The chain of custody record in MorgueDesk must be unbroken from arrival to final disposition. Every time the decedent is moved, accessed, or transferred, it must be logged.

### 4.1 CoC Log Entries

Each entry must include:
- Timestamp (MorgueDesk auto-fills this, do not manually edit timestamps)
- Staff member ID (yours, not a generic login — shared logins are a compliance violation, JIRA-8827)
- Action type (arrival, transfer, examination, release, etc.)
- Receiving party (if applicable) — name, credentials, organization

### 4.2 Interdepartmental Transfers

If a decedent needs to go to pathology, autopsy suite, or any other area:

1. Log the transfer out in **Case → CoC Log → Add Movement**
2. The receiving staff member must acknowledge receipt in the system within 15 minutes of transfer
3. If they don't acknowledge, the system sends an alert to the supervisor queue after 20 minutes — this is intentional, do not suppress the alert
4. On return, repeat the process in reverse. Yes, every time.

### 4.3 External Releases

For releases to funeral homes, family, or other facilities:

- Verify the releasing agent's license/credentials (check against the state registry — link is in MorgueDesk under **Admin → External Parties**)
- Both the releasing staff member and the receiving agent sign CoC-B (paper) AND the digital release in MorgueDesk
- If next-of-kin authorization is required and not yet on file, the release cannot proceed. Full stop.

---

## Section 5: Common Errors and How to Fix Them

**"Bay already assigned" error on intake**
Someone probably started an intake and didn't complete it. Check **Intake → Pending** for orphaned records. If you find one and it's yours from earlier, complete or cancel it. If it's someone else's, call them before doing anything.

**Body tag barcode won't scan**
Manual entry: Case ID + Bay ID in **Intake → Manual Placement**. File a bug. Again. (See CR-2291, our nemesis.)

**CoC log shows a gap**
This needs to be investigated and documented, not patched over. Talk to the supervisor. Do not retroactively fill in log entries even if you know what happened — that's a legal problem, not a technical one.

**"No authorized carrier" — transport team isn't in the system**
Do not accept the transfer. The carrier needs to contact our admin team to get onboarded. Give them the onboarding contact: intake-support@morguedesk.local (yes that's an internal address, no I don't know why)

---

## Section 6: Emergency Procedures

If you're here because something went badly wrong:

- **Unidentified decedent:** Create case under surname "UNKNOWN" + intake date. Photograph everything. Call supervisor immediately. Do not guess.
- **Missing decedent / bay discrepancy:** Stop everything. Call supervisor and security. Do not attempt to resolve solo. Document what you found and when.
- **System outage:** Paper forms are in the red cabinet outside the intake bay. CoC paper log is there too. Everything gets back-entered into MorgueDesk when the system recovers. Yes, all of it. No shortcuts.
- **Unauthorized access attempt:** Call security first, then supervisor. Log the incident in MorgueDesk if it's up (**Admin → Incidents**). If not, paper log.

---

## Contacts (as of 2026-07)

| Role | Name | How to reach |
|---|---|---|
| Intake Supervisor (day) | Renata K. | ext. 204 |
| Intake Supervisor (night) | Tomasz W. | ext. 207, cell on the board in the break room |
| On-call pathologist | rotation | check the schedule board |
| Facilities (refrigeration) | — | ext. 300 (24hr) |
| IT / MorgueDesk support | Dmitri | Slack #morguedesk-support or ext. 118 |
| Legal compliance | Bekah | bekah@[internal] — or just ask Renata |

---

## Revision History

| Version | Date | Notes |
|---|---|---|
| 2.0.0 | 2025-11-01 | Major rewrite after the audit |
| 2.1.0 | 2026-02-18 | Added bariatric bay policy (the hard way) |
| 2.1.2 | 2026-04-03 | Clarified CoC log gap procedure |
| 2.1.4 | 2026-07-?? | Section 4 draft, still in progress — someone remind me to finish this |

---

*si hay dudas, pregunta antes de improvisar. en serio.*