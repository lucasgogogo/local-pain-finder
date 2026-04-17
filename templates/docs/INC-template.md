# INC-YYYYMMDD-<short-name>

> **Template note:** Incident report. Create when something went wrong that's NOT a normal bug — affects core workflow / produces wrong outputs / data pollution / process regression.
> Copy this template to `docs/incidents/INC-YYYYMMDD-<short-name>.md`. Replace placeholders.

---

## Metadata

- Incident date: YYYY-MM-DD
- Detected by: <human | agent | downstream consumer>
- Severity: `low` | `medium` | `high` | `critical`
- Status: `investigating` | `mitigated` | `resolved`
- Related Task / RES: <links>

## What happened

<Brief, factual description of what went wrong. No analysis yet, just facts.>

## Detection

- How was this detected? (manual review / consumer complaint / self-check)
- When was it detected? (vs when it occurred)
- How long was the issue active before detection?

## Impact

- What got polluted / corrupted / wrong?
- Who downstream was affected?
- What decisions might have been made based on wrong data?

## Root cause analysis

### Immediate cause
<What directly caused this — the proximate trigger.>

### Underlying cause
<Why was the system susceptible — the deeper issue.>

### Contributing factors
- <factor 1>
- <factor 2>

## Mitigation (what was done immediately)

- <action 1>
- <action 2>

## Resolution (final fix)

<What permanently resolves this. May reference an ADR if a long-term rule was added.>

## Prevent recurrence

> Every incident MUST produce at least 1 follow-up Task or ADR. "Be more careful next time" doesn't count.

- [ ] Follow-up Task: <TASK-...>
- [ ] ADR (if a rule was added): <ADR-...>
- [ ] Update GOLDEN_PRINCIPLES if a new principle emerged
- [ ] Update CHANNELS.md if a channel-strategy change was made

## Lessons learned

<What does the team / project understand now that it didn't before?>

## Timeline

| Time | Event |
|------|-------|
| YYYY-MM-DD HH:MM | Incident occurred |
| YYYY-MM-DD HH:MM | Detected by <X> |
| YYYY-MM-DD HH:MM | Mitigation applied |
| YYYY-MM-DD HH:MM | Root cause identified |
| YYYY-MM-DD HH:MM | Resolved |
