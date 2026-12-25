# Any other DNS host

General steps. Screen names differ; ask the customer what they see, or for a screenshot without personal data, instead of guessing.

1. **Find the right place.** Look up NS. The name usually shows the company. That is where records are edited, even if the domain was bought elsewhere.
2. **Find the page.** Usual names: DNS, DNS Records, Zone, Zone File, Advanced DNS, Name Server settings.
3. **Save a copy.** Look for Export or Download zone file. Otherwise copy each row: name, type, value, priority, TTL.
4. **Learn how the panel writes names.** Look at an existing record. Main name can be `@`, empty, or the full domain. If existing names are short (`www`), enter short names.
5. **Edit one record.** Leave TTL at the default, or 300 seconds before a planned change.
6. **Read the row again** after saving. Look for a doubled domain, missing characters, or extra quotes.
7. **Verify** with the checker.

## If the panel…
| Situation | Do |
|---|---|
| cuts a long TXT value | Split it into quoted strings of up to 255 characters: `"part1" "part2"` |
| refuses `_` in a name | It cannot hold DKIM or DMARC. Ask support, or move DNS |
| refuses a CNAME on the main name | That is the DNS rule. Use A, or the host's ALIAS or ANAME type |
| manages records for you (website builders) | Look for "custom records" or "advanced". Some allow TXT but lock MX |

## At the registrar
- Two-factor sign-in, auto-renew, a card that does not expire soon, a contact email **not on this same domain**.
- Transfer lock on. For generic endings such as .com, a registrar may refuse a transfer within 60 days of registration or of an earlier transfer, and a change of owner name, company or email can start a 60-day lock ([ICANN](https://www.icann.org/resources/pages/name-holder-faqs-2017-10-10-en), read 2026-12-21). Country endings have their own rules.
