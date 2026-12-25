# Change plan: <domain>

**Goal:** <one line> · **Senders kept:** <list each> · **Saved copy:** <file name> ← must exist before step 1

## Step <n>: <what>
| | |
|---|---|
| Where | <DNS host → page> |
| Type and name | <TXT · _dmarc> |
| Old value | `<exact, or "none">` |
| New value | `<exact>` |
| Why | <one line> |
| Verify | <what to look for, and when: after the old TTL> |
| Way back | <old value back in place> |

*Tell me when this step is done. Then we do the next one.*

## After the last step
- [ ] Check run again
- [ ] Test email from each sender: SPF, DKIM, DMARC pass
- [ ] Next review: <date>, <what decides the next stage>
