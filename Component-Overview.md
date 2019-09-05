| Servicename | Software                    | Description                                               |
| ----------- | --------------------------- | --------------------------------------------------------- |
| db          | MySQL                       | Datastorage for webmail, mail users and their aliases     |
| filter      | rspamd                      | Filters junk mail, does greylisting and signs messages    |
| mda         | Dovecot                     | Provides IMAP and POP3, handles incoming mail with sieve  |
| mta         | Postfix                     | Transfers incoming and outgoing mail                      |
| ssl         | openssl                     | Creates a self signed certificate if none is provided     |
| test        | Bats                        | Runs integration tests, only used for developing          |
| virus       | ClamAV                      | Filters viruses, malware and trojans                      |
| web         | Roundcube, mailserver-admin | Provides an management interface and webmail tool         |
