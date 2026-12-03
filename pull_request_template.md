<!-- HRG change record. The "change-record" check reads this: keep the headings, and write each answer on a new line under its hint. Standard needs only the tier; Normal and High need every section. -->

## Summary
<!-- What changes and why. -->

## Risk tier
<!-- Tick exactly one with [x]. If the change spans tiers, the highest applies. -->
- [ ] Standard: pre-approved type (automated dependency bump, documentation, template text)
- [ ] Normal: application code or config, additive database objects, CI/CD or deploy scripts
- [ ] High: auth, encryption, secrets or ConfigService; CI/CD changes to secrets, permissions or deploy targets; change-control enforcement; infrastructure or network; database schema, data or permission changes; Confidential-data access

<!-- Tick only to restore service or fix an actively exploited vulnerability. -->
- [ ] Emergency

## Risk assessment
<!-- What could break, and who is affected? High: name the failure modes. -->

## Testing
<!-- How you tested outside production (local run, test database, staging, plan/dry-run) and the result. -->

## Code review
<!-- Tick exactly one with [x]. -->
- [ ] Reviewed: a qualified teammate reviewed the code (their approval on this PR)
- [ ] Not reviewed: no qualified reviewer available; exception below (Normal only)
- [ ] Standing risk acceptance (High only, no in-house reviewer): **Reference:** RA-

## Exception
<!-- Only when "Not reviewed", "Standing risk acceptance" or Emergency is ticked. -->
**Why review was unavailable:**

- [ ] Justification recorded in Vanta against this PR

**Safeguards used:**
- [ ] CI build passed
- [ ] Tested outside production
- [ ] Rollback plan below
- [ ] Post-deploy verification below
- [ ] Release approval by someone other than the author

## Rollback plan
<!-- How to undo it: revert and redeploy, restore the previous version, a rollback script (database), or restore from backup. -->

## Post-deploy verification
<!-- How you will confirm it works in production after the deploy. -->
