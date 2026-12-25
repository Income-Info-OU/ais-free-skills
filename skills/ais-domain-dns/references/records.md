# Records: what each one does and how it breaks

Sources are listed at the end. Read 2026-12-21.

| Record | Name | Job | Correct shape | Common error |
|---|---|---|---|---|
| NS | main name | Says which host serves the DNS | Two or more names from one DNS host | Mixed old and new hosts |
| A / AAAA | main name | Website address (IPv4 / IPv6) | An IP from the web host | An old AAAA left behind: some visitors reach the old server |
| CNAME | `www` | Alias to another name | Ends in a name, never an IP | Placed beside other records on the same name; a CNAME must stand alone |
| MX | main name | Where incoming mail goes | Priority + mail server name | Pointing to an IP or a proxied name; old and new provider mixed |
| TXT (SPF) | main name | Lists who may send | `v=spf1 … ~all`, exactly one | Two records; more than 10 lookups; `+all` |
| TXT or CNAME (DKIM) | `<selector>._domainkey` | Public key that proves a signature | Copied from the sender | Domain added twice; key cut; empty `p=` |
| TXT (DMARC) | `_dmarc` | What to do when a check fails, and where reports go | `v=DMARC1; p=…; rua=mailto:…` | Placed on the main name; two records |
| DS | at the registrar | Turns DNSSEC on | From the DNS host | Left on during a nameserver move |
| CAA | main name | Which companies may issue certificates | `0 issue "<ca>"` | Blocks the host's free certificate |

## Checking a paste by hand
1. **SPF:** count TXT records that start `v=spf1`. One is right. Two or more fail as `permerror`.
2. **SPF lookups:** see `spf-merge.md`.
3. **DKIM:** the name ends in `._domainkey`. `p=` must not be empty (empty means revoked). A key split into several quoted strings is normal; they join with no space.
4. **DMARC:** name `_dmarc`, starts `v=DMARC1`, has `p=`. If two exist, both are ignored.
5. **DMARC reports elsewhere:** if `rua` uses another domain, that domain must publish TXT `v=DMARC1` at `<your-domain>._report._dmarc.<their-domain>`. Without it, reports are not sent there.
6. **MX:** a single `0 .` means the domain accepts no mail. With any other MX beside it, it is wrong.
7. **DS present:** DNSSEC is on. Note it before any move. DS lives at the registrar, so a paste without it proves nothing.
8. **A sentence in a TXT record** is not a setting. Show it to the owner and ask who added it.

## The final dot and the double domain
Panels differ. Some add the domain to the name for you. If you type `_dmarc.shop.example` there, you get `_dmarc.shop.example.shop.example`. After saving, read the full name the panel shows.

## Key length
1024-bit RSA works. 2048-bit is stronger; use it if the sender offers it. Below 1024 is too weak.

## Who needs what
| Receiver | Requirement |
|---|---|
| Gmail, every sender | SPF or DKIM |
| Gmail, over 5,000 messages a day | SPF, DKIM and DMARC, plus one-click unsubscribe on marketing mail |
| Outlook.com, Hotmail, Live, over 5,000 a day | SPF, DKIM and DMARC |

Set up all three at any volume.

## Sources
- SPF: [RFC 7208](https://rfc-editor.org/rfc/rfc7208.html)
- DKIM: [RFC 6376](https://rfc-editor.org/rfc/rfc6376.html)
- DMARC: [RFC 9989](https://datatracker.ietf.org/doc/rfc9989/), reports [RFC 9990](https://datatracker.ietf.org/doc/html/rfc9990)
- Null MX: [RFC 7505](https://datatracker.ietf.org/doc/html/rfc7505)
- Gmail: [sender guidelines](https://support.google.com/mail/answer/81126?hl=en)
- Microsoft: [sender requirements](https://techcommunity.microsoft.com/blog/microsoftdefenderforoffice365blog/strengthening-email-ecosystem/4399730)
