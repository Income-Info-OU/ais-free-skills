# Move DNS to a new host without losing mail or the site

Read this before answering any "just change the nameservers" question. Changing nameservers moves **every** record, mail included. Nothing is copied for you, or not all of it.

Sources, read 2026-12-21: Cloudflare [setup](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/index.md), [import and export](https://developers.cloudflare.com/dns/manage-dns-records/how-to/import-and-export/index.md); cPanel [Zone Editor](https://docs.cpanel.net/cpanel/domains/zone-editor/).

## Is a move needed?
To use a new web host, changing the A record is enough. To change registrar, DNS can stay. Move nameservers only when the new DNS host is the goal.

## Order
| # | Step | Verify before going on |
|---|---|---|
| 1 | **Copy everything.** Export the zone at the old host, or copy the panel page by page. A lookup from outside cannot list all names | Copy holds each row of the list below, and the customer confirms nothing is missing |
| 2 | **Lower TTLs** at the old host to 300 seconds, if it allows | Old TTL has passed |
| 3 | **Turn DNSSEC off** at the registrar (remove the DS record), if it is on | No DS record in a lookup, and the DS TTL has passed (often up to 24 hours) |
| 4 | **Create all records at the new host.** Compare with the copy, line by line, even after an automatic scan | Counts match; mail names are not proxied |
| 5 | **Test the new host before switching:** `dig @<new-nameserver> <domain> MX +short`, then A, TXT, `_dmarc`, each DKIM name | Same answers as the old host |
| 6 | **Switch nameservers** at the registrar: remove the old ones, add the new ones | NS lookup shows only the new ones. Allow up to 24 hours, sometimes 48 |
| 7 | **Test:** open the site with and without www; send mail in and out | Both work; test email shows SPF, DKIM, DMARC pass |
| 8 | **Turn DNSSEC on** at the new host and add its DS record at the registrar | DS lookup shows the new value; the site still opens |
| 9 | **Keep the old zone** for at least a week. Change nothing there | |

Avoid Fridays, launches and sale days. Do not edit records between steps 4 and 6; if you must, edit both hosts.

## Why DNSSEC comes first
The DS record at the registrar is the old host's fingerprint. If the nameservers change while it stays, checking resolvers refuse the new answers, and the site and mail vanish for their users. Removing DS **and waiting out its TTL** is the safe way.

## Copy list: what people forget
Give one row per record with its exact value. Never merge rows; the customer ticks them off one by one. Only long DKIM keys are named instead of shown.
- both or all MX records, with priorities
- SPF, every DKIM name (TXT **or** CNAME), `_dmarc`
- `www`, shop, booking, help and status sub-domains
- `autodiscover`, `autoconfig` and SRV records for mail apps
- verification TXT records (some services check them again later)
- CAA, and any wildcard `*`
- NS records of a delegated sub-domain

Do not copy the old host's own SOA and main NS records.

## Way back
- **Before step 6:** nothing public has changed except DNSSEC. Add the old DS record again to restore it.
- **After step 6:** put the old nameservers back at the registrar. The old zone still answers, which is why it stays. Do this only while no new DS record is in place; if step 8 is done, remove that DS and wait its TTL first.
- Write the old nameservers and old DS value in the saved copy before step 3.

## Mail during the switch
For a day, some senders ask the old host and some the new one. With the same MX in both, all mail arrives. Moving the mailbox itself is a separate job; never do both on one day.
