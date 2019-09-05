All configuration variables can be found in the `.env` file in the root folder of docker-mailserver.

| Variable            | Description                                                                  |
| ------------------- | ---------------------------------------------------------------------------- |
| MAILNAME            | Should match your reverse DNS record                                         |
| POSTMASTER          | Mail address of the system's administrator                                   |
| FILTER_MIME         | Discard mails with suspicious files attached (see [Filters](#Filters))       |
| FILTER_VIRUS        | Discard mails with virus or malware files attached (see [Filters](#Filters)) |
| ENABLE_IMAP         | Enable IMAP4 support                                                         |
| ENABLE_POP3         | Enable POP3 support                                                          |
| CONTROLLER_PASSWORD | Password for accessing the rspamd web interface                              |