# SPF: one record, every sender, at most 10 lookups

Rules from [RFC 7208](https://rfc-editor.org/rfc/rfc7208.html) §3.2, §4.5, §4.6.4. Read 2026-12-21.

## Merge
1. Write down every SPF record found and every service that sends mail.
2. Take the parts between `v=spf1` and the ending from each record. Drop exact repeats.
3. Join them behind one `v=spf1`, with one ending.
4. Compare with the list from step 1. Each sender in use must be there.
5. Count the lookups.
6. **Edit one existing record, then delete the others.** In that order the edited record is already complete.

```
before   v=spf1 include:_spf.google.com ~all
         v=spf1 include:spf.news.example ip4:203.0.113.9 ~all
after    v=spf1 include:_spf.google.com include:spf.news.example ip4:203.0.113.9 ~all
```

**Ending.** `~all` = "others are suspicious". `-all` = "others fail". Use `~all` while senders are still being found; DMARC does the enforcing. Use `-all` for a domain that never sends. Never `+all` or `?all`: they stop nobody. If the old records differ, choose `~all` and say so.

## Does this service belong in SPF?
SPF is checked against the hidden return address, not the From address people see. Many services use their own return domain, so adding their `include:` changes nothing and wastes lookups. Follow the service's own domain page. If it asks only for DKIM or CNAME records, do not add an SPF part.

## Count
| Costs 1 lookup, plus what is inside it | Costs 1 | Costs 0 |
|---|---|---|
| `include:` `redirect=` | `a` `mx` `ptr` `exists:` | `ip4:` `ip6:` `all` |

Each `include` is opened and its own lookups are added. The script does this. By hand, without the contents of the includes, the total is unknown: say so.

Over 10 means `permerror`. Receivers read the record from left to right, so a sender listed early may still pass, while others, and all of them at strict receivers, fail. Exactly 10 passes but the next change at any sender can break it. Aim for 8 or fewer. More than two lookups that find nothing can also fail the record.

## Get back under 10, best first
1. **Remove services no longer used.** Confirm with the customer first.
2. **Remove parts that do nothing:** `a` and `mx` when that server sends no mail; services that use their own return domain.
3. **Move one sender to a sub-domain**, for example newsletters from `news.shop.example`. A sub-domain has its own SPF record and its own 10 lookups. The From address changes, and the sender's DKIM must be set for the sub-domain too.
4. **Replace `include` with fixed `ip4:` ranges** only for a server the customer controls. Services change their ranges without notice, and mail then fails.
