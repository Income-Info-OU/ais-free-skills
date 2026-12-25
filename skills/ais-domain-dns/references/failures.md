# Failures: symptom, cause, fix, way back

Before each fix, save the old value. Way back, unless the row says otherwise: put the old value back.

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | `spf=permerror`; mail fails after a new tool was added | Two SPF records | Merge into one, `spf-merge.md` |
| 2 | `spf=permerror`; the record looks correct | Over 10 lookups | Remove unused senders, or use a sub-domain. Exactly 10 still passes |
| 3 | An old service can still send as you | Its `include:` was never removed | Confirm it is not in use, then remove it from SPF, and its DKIM record too |
| 4 | `dkim=fail`, or the service says "not verified" | Key cut, or a space or line break added while pasting | Copy it again from the service. Long keys may be split into quoted strings |
| 5 | `dkim=fail` with a correct key | The message was changed on the way, by a forwarder, mailing list or mail filter | Test with a direct email. If that passes, the record is fine |
| 6 | Service cannot find DKIM; the panel shows it | Domain added twice: `s1._domainkey.shop.example.shop.example` | Enter only the part before the domain |
| 7 | DMARC "not found" | It sits on the main name | Move it to the name `_dmarc` |
| 8 | Newsletters or invoices vanish after DMARC was tightened | `quarantine` or `reject` before all senders were aligned | Go back to `p=none` now, set up DKIM for the sender, prove it, then tighten |
| 9 | No DMARC reports arrive | No `rua`; or it uses another domain that gave no permission; or mailbox full | Use a mailbox on the same domain, or ask the other domain to publish the permission record |
| 10 | Mail stops after a move to a new DNS host | MX or DKIM was not copied | Add them at the new host from the saved copy. If there is none, read them from the old host's panel |
| 11 | Site and mail vanish for some people after a move | DNSSEC DS record of the old host still at the registrar | Remove the DS record and wait for its TTL. Way back: old nameservers with the old DS |
| 12 | A record was edited, nothing changes | Edited at a host that does not serve the domain | Look up NS; edit there |
| 13 | Incoming mail or mail apps fail after CDN was turned on | Mail name is proxied | Set mail names to "DNS only" |
| 14 | Site and mail stop on the same day; NS shows parking servers | Domain expired or card failed | Renew at the registrar today. Recovery later can cost more and is not certain |
| 15 | SPF and DKIM pass, `dmarc=fail` | Pass is for the service's domain, not yours | Turn on "custom domain" or "domain authentication" in the service so DKIM signs with your domain |
| 16 | Site works without www but not with it, or the other way | `www` or main-name record missing, or the host does not know the name | Add the record, and add the name in the web host's panel |
| 17 | Some visitors see the old site | Old AAAA record, or a cache | Fix or remove AAAA; wait for the old TTL |
| 18 | Certificate cannot be issued | CAA record does not name the issuer, or DNS points elsewhere | Add the issuer the host names |
| 19 | All pass, mail still in spam | Not DNS | Check complaints (Gmail asks for under 0.3%), list source, content, sudden volume |

## Reading `Authentication-Results`
```
spf=pass  smtp.mailfrom=bounce.news.example     passes for news.example, not for you
dkim=pass header.d=shop.example                 passes for your domain
dmarc=pass header.from=shop.example             DKIM matched the From domain, so DMARC passes
```
Here SPF alone would not be enough. The DKIM line saves it.

## "The change does not show"
Work through these in order: right DNS host (NS)? saved? right full name? old TTL passed? Compare two resolvers, or ask the serving nameserver directly: `dig @<nameserver> <name> <type> +short`. A name that did not exist before can also be remembered as missing for a while.
