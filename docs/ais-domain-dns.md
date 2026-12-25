# Domain, DNS and Email Records: set up your domain with Claude

A free skill for Claude. It checks your domain's public records, explains each problem in plain words, and guides the fix one change at a time: a saved copy first, a test after, and a way back. **You make every change in your own account.**

**Asked in the Claude app:** "My newsletters go to spam. […] What is wrong and exactly what do I change?"
> Your mail has two SPF records, which makes SPF fail for everything you send, and your newsletter tool has no signature record (DKIM) or DMARC policy. Any one of these can send newsletters to spam. I checked the records you pasted by hand; I did not look up your live domain.
>
> First: export or copy your DNS page before changing anything, so you can go back.

The start of a real answer, words unedited, with made-up test records (2026-12-25, v0.9.2). Read [the whole answer](../examples/ais-domain-dns/4-newsletter-claude-app.md).

Free, MIT licence · one read-only script, two public DNS services · v1.0.0 · last update 2026-12-25 (UTC)

**Install:** see [Add it once](../README.md#add-it-once).

## Who it's for / not for
**For:** solo founders, online sellers and small businesses who own a domain, or are about to buy one, and are not DNS experts.
**Not for:** mail-server operators, bulk cold email, or anyone who wants an AI to log in and change DNS for them.

## What it does
| Say | You get |
|---|---|
| "Check my domain shop.example" | A report: OK, Fix, Missing, Improve or Unknown, with reasons |
| "I just bought a domain, what now?" | An ordered set-up plan |
| "Add my newsletter tool to my domain" | One merged SPF record that keeps every sender, plus the DKIM and DMARC steps |
| "My receipts go to spam" | What is wrong in the records or the test email and how to fix it, or a clear "the records are not the cause" |
| "Move my DNS to a new host" | A copy list, the DNSSEC order, tests before the switch, and a way back |
| "This domain never sends mail" | The records that say so |

## If lookups are blocked
This can happen in the Claude app: by default, code there reaches only package sites. In our test on 2026-12-25 a live lookup worked; we did not record that account's network setting. If yours is blocked, the skill says so and asks you to paste your records. Claude then checks the paste with the script, or by hand if the script does not run, and says which.

To allow live lookups instead, open **Settings → Capabilities**, turn on network egress and add only `dns.google` and `cloudflare-dns.com` as allowed domains. The menu can differ by plan (from the documentation, read 2026-12-22, not click-tested).

## The one script
`skills/ais-domain-dns/scripts/dns_check.py` is read-only Python with no extra packages. It sends DNS questions (your domain, the hosts its records point to, and the record type) over HTTPS to two public resolvers, `dns.google` and `cloudflare-dns.com`. It changes nothing, asks for no login and never contacts AIS. Details: [SECURITY.md](../SECURITY.md).

You can use it without AI. Download the files, open a terminal in the main folder and run (Python 3.8 or newer):
```
python3 skills/ais-domain-dns/scripts/dns_check.py example.com
```
On Windows, write `python` instead of `python3`.

## What it does NOT do
- Sign in, change, buy, renew or delete anything.
- Promise that your mail reaches the inbox. Correct records let mailbox providers verify you; they still decide.
- List every sub-domain. DNS does not allow it, so the skill asks for an export when a full list matters.
- Move website files or mailboxes.

## Tested in
| Tool | Version | Date (UTC) |
|---|---|---|
| Claude app (claude.ai) | skill v0.9.2: 3 tasks | 2026-12-25 |
| Claude Code 2.1.358 on Windows 11, started with `--plugin-dir` | skill v0.9.2: 4 tasks, 2 of them repeated · v0.9.3: 3 tasks | 2026-12-25 |

The skill files of v1.0.0 are the same as those of v0.9.3. Our 30 offline tests of the script pass. Installing the plugin was tested once, in Claude Code 2.1.358 on Linux from a local copy (2026-12-25). Not tested yet: v0.9.3 or later in the Claude app, the plugin in the Claude app, adding it from GitHub, copying the skill to `~/.claude/skills/`, and full tasks with the installed plugin in Claude Code on Mac, Linux or WSL. Examples 1 to 3 come from an earlier test of v0.9.0 in a cloud session.

The cPanel and Cloudflare guides are written from the official documentation (read 2026-12-21) and are not click-tested yet.

## Next step
See which tools fit your kind of business, level by level: [AIS Stack Builder](https://stack.ai-skills.ee).


## Disclaimer
AIS products are tools and templates. Results depend on how you use them. No income or business results are promised.
AI can make mistakes. Keep the saved copy and check each record before you save it. DNS mistakes can stop a website or email.
Product names belong to their owners. This skill is independent and is not endorsed by them.

AIS is an independent product of INCOME INFO OÜ, not affiliated with or endorsed by Anthropic.
AIS is a brand of INCOME INFO OÜ, Estonia.
