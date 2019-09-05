Junk mail is filtered by [rspamd](https://rspamd.com/). Optionally [ClamAV](https://www.clamav.net/) can be used to filter viruses, trojans and so on aswell.
Another possibility is to block suspicious files (bat, com, exe, dll, vbs, docm, doc, dzip) directly.

| Method                                                               | .env Variable       |
| -------------------------------------------------------------------- | ------------------- |
| rspamd                                                               | -                   |
| ClamAV virus & malware filtering                                     | FILTER_VIRUS        |
| Block attachments by type (bat, com, exe, dll, vbs, docm, doc, dzip) | FILTER_MIME         |