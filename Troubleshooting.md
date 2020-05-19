# How can I start the services?
> bin/production.sh up -d

# How can I stop the services?
> bin/production.sh stop

# The mailserver-ssl container is exiting all the time
Not a problem! This container is used to create self-signed certificates. It will exit, if they're already certificates existing.