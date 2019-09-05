docker-mailserver supports mail signing with DKIM keys.

To configure DKIM, log in to the management interface, chose DKIM from the menu bar and select the domain you want to start using DKIM with.

After generating the private key, you have to add a DNS TXT record to your domain. The management interface will check the DNS record for you. If everything is okay, you can enable DKIM. From now on, all outgoing emails sent from that domain will be signed with the new key.


***

More information:

https://en.wikipedia.org/wiki/DomainKeys_Identified_Mail

https://dkimvalidator.com/