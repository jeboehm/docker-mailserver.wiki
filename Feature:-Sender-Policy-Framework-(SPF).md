> An SPF (Sender policy framework) record is a type of Domain Name Service (DNS) record that identifies which mail servers are permitted to send email on behalf of your domain.

docker-mailserver checks incoming mails for valid SPF records. See [this page](https://www.spfwizard.net/) for a guide
to set up your own domains for SPF.

Once you have your `spf` string (e.g. `v=spf1 mx a ip4:123.234.123.234/32 a:domain-1.tld a:domain-2.tld a:domain-3.tld -all`), you insert this string as a `TXT` record like such if your nameserver provider has these 4 fields:

| Subdomain | Type | Priority | Target
| --- | --- | --- | ---
 |   | TXT  |   |  v=spf1 mx a ip4:123.234.123.234/32 a:domain-1.tld a:domain-2.tld a:domain-3.tld -all
 | 2020._domainkey  | TXT  |    | v=DKIM1;h=sha256;t=s;p=MIIB...the whole public key as provided by roundcube...DAQAB
 | _dmarc  | TXT  |  | v=DMARC1;p=quarantine;pct=100;rua=mailto:rua@domain-1.tld;ruf=mailto:ruf@domain-1.tld;adkim=s;aspf=r  

- Mind you: the subdomain field for `SPF` is **empty**.

- Check the validity of all entries with https://www.appmaildev.com/de/dkim

----------------------------------------------------------------------------------------------------------------------

For the record:

- `SPF`: 
  -  ip4:123.234.123.234 is the IP of the machine the mail record points to
  - `domain-1.tld` is the domain handling `roundcube` on `port 81`
  - `domain-2.tld` and `domain-3.tld` etc. are the domains served by this mail domain -- as far as I see, this is not necessary
- `DKIM`
  - Roundcube provides for the code:
    - first `recreate private key`
    - next `edit`
    - The public key is very long and presented in blocks. 
    - You can just copy and paste that; maybe it works. Roundcube will insert `backslashes`; remove those. 
    - Maybe that doesn't hurt, but you can also rectify the block without any spaces in the public-key.
    - The whole sequence was split by my nameservice provider with spaces anyway, each block surrounded by quotes. 
  - In order to check `DKIM`, you have to provide a `signature `. 
    - Some services understand only the first part, conventionally the current year (like https://dmarcian.com/dkim-inspector/), others want the whole sequence (i.e. `2020._domainkey`) or don't care.
    - Roundcube gives you `2020._domainkey.domain-1.tld` -- this will not work. 
- `DMARC`
    - Replace your e-mail addresses here.