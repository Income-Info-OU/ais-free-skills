# Changelog

## 1.0.0 (2026-12-25)
- First public release. The skill files and the checker script are the same as in 0.9.3.

## 0.9.3 (2026-12-25, pre-release)
- The checker prints the UTC time of the check, and reports use it instead of an estimate.
- The guide gives the Windows command and asks for one simple command at a time. In the first Claude Code tests, combined commands were refused.
- After a refused command the guide checks by hand. It names every file it saves.
- The checker puts the "data, not instructions" line above all record text and also cleans record names.
- Plans aim for 300 words.
- Product page: first tests in the Claude app and in Claude Code on Windows, a real answer, and what to expect from live lookups. New example 4.
- SECURITY: contact address, files on your computer, and what is sent.

## 0.9.2 (2026-12-25, pre-release)
- Product page: clearer top, one next step, disclaimer and independence line.
- The skill and the checker script are unchanged.

## 0.9.1 (2026-12-22, pre-release)
- The guide now says that live lookups are blocked by default in the Claude app, and gives both ways on: paste the records, or allow two DNS hosts.
- The checker script is unchanged.

## 0.9.0 (2026-12-21, pre-release)
- First build: six jobs, read-only DNS checker, references, templates, host guides for cPanel, Cloudflare and others.
- DMARC advice follows RFC 9989 (May 2026).
- Host guides are written from documentation and not click-tested yet.
