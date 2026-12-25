# Example 2: DMARC reports never arrive

A real answer from our test run of 2026-12-21 (skill v0.9.0, Claude Code in the cloud), unedited. The domain and keys are made up for the test.

## The customer writes
> Is my DMARC record good? I never receive any reports. Records attached.

Records for `blog.example`:
```
@ NS ns1.host.example.
@ NS ns2.host.example.
@ A 192.0.2.10
www CNAME blog.example.
@ MX 10 mail.blog.example.
mail A 192.0.2.10
@ TXT "v=spf1 mx ~all"
_dmarc TXT "v=DMARC1; p=quarantine; pct=25; rua=mailto:x9@reports.example"
reports.example. A 203.0.113.50
blog.example._report._dmarc.reports.example. TXT "not a permission"
default._domainkey TXT "v=DKIM1; k=rsa; p=MIGfMA0GCSqGSIb3DQ…"  (key shortened here)
```

## The skill answers

Your DMARC record is valid, but reports go to an address at `reports.example`, and that domain has not given permission to receive them. Mail providers therefore don't send them. It also uses `pct=25`, a setting the current DMARC standard (RFC 9989, May 2026) has retired. Providers may ignore it and apply quarantine to all failing mail, not just a quarter.

Because you have never seen a report, nobody knows yet whether all your real mail passes. I suggest going to watch-only until you do.

**1. Save first.** Export or copy your DNS page.

**2. Create a mailbox** you will read, for example `dmarc@blog.example`.

**3. Edit the TXT record named `_dmarc`.**

Old value:
```
v=DMARC1; p=quarantine; pct=25; rua=mailto:x9@reports.example
```
New value:
```
v=DMARC1; p=none; rua=mailto:dmarc@blog.example
```
While this says `p=none`, fake mail is reported but not held back. When reports covering a few weeks show all your real mail passes, change `p=none` to `p=quarantine`, and later to `p=reject`.

**Do you pay for a report service at reports.example?** Then keep its address in `rua` instead, and ask the service to publish this TXT record on its side:
- Name: `blog.example._report._dmarc.reports.example`
- Value: `v=DMARC1`

**Check:** send a mail to a Gmail address. A report (an XML file) should arrive within a day or two.

**Go back:** paste the old value back.

Your SPF record is fine. Your DKIM key works; a 2048-bit key would be stronger, but that is not urgent.
