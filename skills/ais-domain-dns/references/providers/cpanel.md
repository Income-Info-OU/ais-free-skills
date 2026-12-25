# cPanel hosts

Status: written from the cPanel documentation read 2026-12-21, **not click-tested yet**. Menu names can differ by theme. Sources: [Zone Editor](https://docs.cpanel.net/cpanel/domains/zone-editor/), [Email Deliverability](https://docs.cpanel.net/cpanel/email/email-deliverability-in-cpanel/).

**First:** cPanel only controls DNS if the domain's nameservers belong to this host. If they point elsewhere, edits here change nothing.

## Save a copy
The documentation describes no export button. Open **Domains → Zone Editor → Manage**, set the filter to All, and copy every page into `dns-backup.md`.

## SPF and DKIM for the hosting mailbox
**Email → Email Deliverability** lists each domain with SPF, DKIM, DMARC and PTR status. **Manage** shows the suggested records. **Repair** writes them, but only when this cPanel serves the DNS; otherwise copy the shown values to the real DNS host.

Repair knows the hosting server only. If a newsletter or shop tool is already in SPF, use Manage, compare, and keep every sender.

## Add or edit a record
1. **Domains → Zone Editor → Manage** next to the domain.
2. **Add Record**, choose the type.
3. Name: cPanel shows the full name with a final dot, for example `_dmarc.shop.example.`. Check that the domain is not doubled.
4. Paste the value, **Save Record**, then read the row again. The form accepts wrong text without a warning.

The DMARC form has a **Percentage** field. That is the retired `pct` tag. Use the raw TXT form, or remove `pct` afterwards.

## Do not press
**Reset DNS Zone** erases your changes and returns to defaults.

## DNSSEC
Keys are made in Zone Editor → DNSSEC, and the DS record goes to the registrar. Remove the DS at the registrar before you delete keys or move away.
