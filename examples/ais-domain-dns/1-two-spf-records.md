# Example 1: Newsletters go to spam

A real answer from our test run of 2026-12-21 (skill v0.9.0, Claude Code in the cloud), unedited. The domain and keys are made up for the test.

## The customer writes
> My newsletters go to spam. I use Google for my inbox and a newsletter tool (News) for campaigns. These are my DNS records. What is wrong and exactly what do I change? I am not technical.

Records for `shop.example`:
```
@ NS ns1.host.example.
@ NS ns2.host.example.
@ A 192.0.2.10
www CNAME shop.example.
@ MX 1 smtp.google.com.
smtp.google.com. A 198.51.100.7
@ TXT "v=spf1 include:_spf.google.com ~all"
@ TXT "v=spf1 include:spf.news.example ~all"
google._domainkey TXT "v=DKIM1; k=rsa; p=MIIBIjANBgkqhkiG9w0…"  (key shortened here)
_spf.google.com. TXT "v=spf1 include:_netblocks.google.example ip4:198.51.100.0/24 ~all"
_netblocks.google.example. TXT "v=spf1 ip4:198.51.100.0/25 ~all"
spf.news.example. TXT "v=spf1 ip4:203.0.113.0/26 ~all"
```

## The skill answers

Your domain has two SPF records, and only one is allowed. SPF is the list of services that may send mail as you. With two lists, the check fails for all your mail, Google included. I also see no DKIM record for News. DKIM is a signature that proves a mail really comes from you.

Your website, incoming mail and Google's DKIM record look fine.

**1. Save first.** Open your DNS page at the company that runs your DNS (its nameservers are `ns1.host.example` and `ns2.host.example`). Export the page, or copy every row.

**2. Merge the two SPF records.** Both are type TXT on the main name (`@`).

Edit this one:
```
v=spf1 include:_spf.google.com ~all
```
so that it reads:
```
v=spf1 include:_spf.google.com include:spf.news.example ~all
```
Then delete this one:
```
v=spf1 include:spf.news.example ~all
```

**3. Turn on DKIM in News.** In News, find the page called "domain authentication" or "sending domain" and add `shop.example`. Copy each record it shows into your DNS page exactly, then press Verify in News. Only News can give you these values.

**4. Add DMARC.** It tells you who sends mail in your name. There is none today. In watch-only mode it blocks nothing.
- Type: TXT
- Name: `_dmarc`
- Value, with a mailbox you really read:
```
v=DMARC1; p=none; rua=mailto:dmarc@shop.example
```

**Check:** wait a few hours, then send a test newsletter and a normal email to a Gmail address. In Gmail, open the three-dot menu, then "Show original". SPF, DKIM and DMARC should all say PASS.

**Go back:** put the old values from your copy back, and delete the records you added.

This lets Gmail and others verify you, but they still decide what goes to spam. If all three pass and newsletters still land there, the cause is content or the address list, not DNS.

Start with steps 1 and 2, and tell me when they are done. Does anything else send mail for you, such as your shop or an invoice tool? It may need adding too.
