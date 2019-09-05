## Upgrading from version 2.x
Version 3.0 will change mail submission from port 25 (smtp) to port 587. You need to add another port binding
to ```docker-compose.production.yml``` and your mail clients have to be reconfigured.