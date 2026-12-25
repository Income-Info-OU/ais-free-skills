# AIS Free Skills

Free skills for Claude that help you set up and run an online business. The first one covers your domain, DNS and email records. More are planned, following the levels of the [AIS Stack Builder](https://stack.ai-skills.ee), and they will arrive in this same plugin.

## Add it once
**Claude on the web or desktop**
1. In **Settings → Capabilities**, turn on **Code execution and file creation** (it can also be named **Create and edit files**).
2. Open **Customize → Plugins** and select **Add → Add marketplace**.
3. Enter `Income-Info-OU/ais-free-skills`.
4. Open the plugin **AIS Free Skills** and select **Add**.
5. To receive new skills, turn on **Sync automatically** on the marketplace, or select **Check for updates** now and then.

On Team and Enterprise plans, an Owner decides whether you can add a marketplace. Menus can differ by plan (from the documentation, read 2026-12-25, not click-tested).

**Claude Code**
```
/plugin marketplace add Income-Info-OU/ais-free-skills
/plugin install ais-free-skills@ais-skills
```
To receive new skills, run `/plugin`, open the **Marketplaces** tab, select `ais-skills` and turn on auto-update, or choose **Update marketplace** now and then (from the documentation, read 2026-12-25).

Then write normally, for example: "Check my domain example.com".

## Skills
| Skill | Version | What it does | Guide |
|---|---|---|---|
| Domain, DNS and Email Records | 1.0.0 | Checks a domain's DNS and email records, explains each problem in plain words, and guides the fix with a saved copy, a test and a way back. You make every change yourself. | [Guide](docs/ais-domain-dns.md) · [Changes](docs/ais-domain-dns-changelog.md) |

Each guide shows what to ask, a real answer, where the skill was tested and what it does not do.

## Questions and problems
Open an [issue](https://github.com/Income-Info-OU/ais-free-skills/issues) to ask a question, report a mistake or suggest a skill. Issues are public: leave out passwords, keys and private mail. Report a security problem by email to sec@ai-skills.ee, not in an issue.

## Good to know
- You sign in, pay and make every change yourself.
- Scripts and network calls are listed in [SECURITY.md](SECURITY.md). [CHECKSUMS.txt](CHECKSUMS.txt) holds the SHA-256 of every other file.
- For Claude only. Other AI tools are not tested.

## Disclaimer
AIS products are tools and templates. Results depend on how you use them. No income or business results are promised.

AI can make mistakes. Review important outputs before you act on them.

MIT licence. AIS is an independent product of INCOME INFO OÜ, not affiliated with or endorsed by Anthropic.

AIS is a brand of INCOME INFO OÜ, Estonia.
