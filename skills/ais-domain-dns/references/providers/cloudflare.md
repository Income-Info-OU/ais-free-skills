# Cloudflare

Status: written from Cloudflare documentation read 2026-12-21, **not click-tested**. Sources: [setup](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/index.md), [import and export](https://developers.cloudflare.com/dns/manage-dns-records/how-to/import-and-export/index.md).

## Save a copy
**DNS → Records → Import and Export → Export** gives a BIND text file with all records. The checker reads it with `--records`.

## Add or edit a record
**DNS → Records → Add record.** Enter only the part before the domain (`_dmarc`, `s1._domainkey`), or `@` for the main name.

## Orange cloud or grey cloud
| Record | Setting |
|---|---|
| Website A, AAAA, `www` | Proxied (orange) if you want the CDN |
| Anything mail uses: MX target, `mail`, `smtp`, `imap`, `autodiscover` | **DNS only (grey)**. The proxy carries web traffic, not mail |
| DKIM CNAME, verification CNAME | **DNS only** |

If the MX target is the same name as the website, make a separate `mail` name with its own grey A record and point MX to that.

DKIM CNAMEs can also break when "CNAME flattening" is set for all CNAMEs. Leave it at the default, main name only.

## Moving a domain here
Follow `../move-nameservers.md`. Cloudflare scans the old DNS when you add the domain, but the scan can miss records. Compare it with your copy. DNSSEC must be off at the registrar first. Nameserver changes can take up to 24 hours.

## Email Routing
It forwards incoming mail and manages its own MX records. Turning it on beside an existing inbox takes over that inbox's incoming mail. It is not a mailbox and does not replace a sending service.
