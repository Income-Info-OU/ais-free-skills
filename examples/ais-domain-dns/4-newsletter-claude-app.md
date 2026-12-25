# Example 4: The same question in the Claude app

A real answer from the Claude app, 2026-12-25, skill v0.9.2. The words are unedited; the app's formatting was lost when the text was copied. The domain and keys are made up for the test. The question and records are those of example 1.

Two notes from our check: Gmail demands DMARC only from senders of more than 5,000 messages a day to Gmail, and the wait before the test is the old record's TTL, which can be longer than an hour.

## The answer
> Your mail has two SPF records, which makes SPF fail for everything you send, and your newsletter tool has no signature record (DKIM) or DMARC policy. Any one of these can send newsletters to spam. I checked the records you pasted by hand; I did not look up your live domain.
>
> First: export or copy your DNS page before changing anything, so you can go back.
>
> 1. Merge the two SPF records into one. SPF is the list of services allowed to send as you, and only one such record is allowed.
>
> Delete both of these:
>
> `@ TXT "v=spf1 include:_spf.google.com ~all"`
>
> `@ TXT "v=spf1 include:spf.news.example ~all"`
>
> Add this one:
>
> `@ TXT "v=spf1 include:_spf.google.com include:spf.news.example ~all"`
>
> This uses 3 of the 10 lookups SPF allows.
>
> 2. Add the DKIM record from News. DKIM is a signature that proves a message really came from your domain. You have one for Google (google._domainkey) but none for News. Open the domain or "sender authentication" page in News and copy the record it shows into your DNS exactly. I can't write this for you, because the value is unique to your account.
>
> 3. Add a DMARC record. DMARC tells mailbox providers what to do with mail that fails the checks, and Gmail expects one from newsletter senders. Start in watch-only mode:
>
> `_dmarc TXT "v=DMARC1; p=none; rua=mailto:YOUR-ADDRESS"`
>
> Replace YOUR-ADDRESS with an inbox you read. Reports will arrive there. Don't tighten the policy yet.
>
> Your MX record (incoming mail), website records and Google DKIM are fine, so leave them alone.
>
> To check: wait about an hour, then send a newsletter test to a Gmail address. Open it, choose "Show original", and look for PASS next to SPF, DKIM and DMARC. Paste me the Authentication-Results line if any says FAIL.
>
> To go back: put the old values back from your saved copy.
>
> Correct records let Gmail verify you, but they can't guarantee the inbox. If all three pass and mail still goes to spam, the cause is content or list quality, not DNS.
>
> Which company do you log in to for your DNS page? With that I can give you the exact screens and buttons, one change at a time.
