# DMARC: watch, then tighten

Standard: [RFC 9989](https://datatracker.ietf.org/doc/rfc9989/) (May 2026, replaces RFC 7489). Reports: [RFC 9990](https://datatracker.ietf.org/doc/html/rfc9990). Read 2026-12-21.

## What it does
DMARC passes when SPF **or** DKIM passes **for the same domain as the From address**. This match is called alignment. By default a sub-domain counts as a match.

It stops people using your exact domain in the From line. It does not stop look-alike names such as `sh0p.example`, or a stranger's address with your name beside it.

## Stages
| Stage | Record at `_dmarc` (TXT) | Move on when |
|---|---|---|
| 1 Watch | `v=DMARC1; p=none; rua=mailto:<mailbox you read>` | Reports cover a full sending cycle (at least one newsletter, one invoice run) and every real sender passes |
| 2 Quarantine | `v=DMARC1; p=quarantine; rua=mailto:<mailbox>` | Again a full cycle, with no real sender failing |
| 3 Reject | `v=DMARC1; p=reject; rua=mailto:<mailbox>` | Keep reading reports; every new sender is set up before its first mail |

- Before stage 1: SPF and DKIM are in place. [Google](https://knowledge.workspace.google.com/admin/security/set-up-dmarc) advises waiting 48 hours after them.
- Two to four weeks per stage is a common pace, not a rule. A monthly sender needs longer.
- **Going back** is always the same: publish the record of the stage before.

## "Set it to reject today"
Do not give `p=reject` as today's record when any sender is unproven. Say which sender would be lost and why. Give today's fixes, the watch-only record, and what must be true for the next stage. If someone is faking the domain now, shorten the stages by proving each sender with a test email rather than by skipping the proof.

Ready for reject means: one valid SPF record, DKIM on for every sender, a test email from each shows `dmarc=pass`, and reports show no unknown real sender.

## Old `pct` tags
`pct=25` asked receivers to apply the policy to part of the mail. RFC 9989 made it historic, so receivers may ignore it, and the full policy then applies. Remove it. Decide on the real level:
- still finding senders: `p=none`
- all senders proven: the full `p=quarantine` or `p=reject`

`t=y` is the new test flag. It asks receivers to act one level lower: `reject` as `quarantine`, `quarantine` as `none`. It does nothing with `p=none`. Support is still new, so do not depend on it.

Some vendor pages still show `pct`. If the customer asks why you differ, name the standard and its date.

## Reports
- They are XML files, one or more a day from each large receiver. Use a separate mailbox or a report service.
- `rua` at another domain needs a permission record **published by that domain**: TXT `v=DMARC1` at `<your-domain>._report._dmarc.<their-domain>`. A report service normally does this. Without it, reports never arrive.
- `ruf` (copies of single failed messages) is rarely sent and can hold personal data. Leave it out.

## A domain that never sends mail
First ask: does anyone use an address at this domain, for sending or receiving, including invoices, website forms and sign-ups? Null MX stops all incoming mail.

| Type | Name | Value |
|---|---|---|
| TXT | main name | `v=spf1 -all` (replaces any other SPF record) |
| TXT | `_dmarc` | `v=DMARC1; p=reject` |
| MX | main name | priority `0`, server `.` (a single dot), as the only MX |

If the customer still wants to receive mail there, leave MX alone. If the panel refuses the dot, leave MX out; SPF and DMARC still protect.
