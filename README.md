# bastille-crowdsec
This BastilleBSD Template installs  Crowdsec (Local API) as Decision Database / Processor for other jails and host.
It's designed to run with a bouncer for PF on the host system. Any process in any jail can use this service to protect itself against malicious traffic.

The master service ensures that all different services send their data to the Crowdsec API, so that a consistent decision can be made.
See Crowdsec Documentation at https://doc.crowdsec.net/u/user_guides/multiserver_setup or https://www.crowdsec.net/blog/multi-server-setup for details.

The Crowdsec Jail requires a database to store its data: This template uses MariaDB as the database. 
Also, the Crowdsec installation exposes its service on port 8080, and activates auto-registration.
See file ```/usr/local/etc/crowdsec/config.yaml``` for details. This one is linked from global server config repository.

## API Credentials
You'll find the API credentials in the file ```/usr/local/etc/crowdsec/local_api_credentials.yaml```.

## Useful Commands
```sh
cscli lapi register --machine MyMachineName --url <lapi_url>

cscli lapi register --machine MyMachineName --url <lapi_url> --token long_token_that_is_at_least_32_characters_long

cscli machines validate MyMachineName
cscli machines list

cscli lapi status
```

## Local Overrids
Configuration files that support .yaml.local:
- config.yaml
- local_api_credentials.yaml
- simulation.yaml
- bouncers/crowdsec-firewall-bouncer.yaml
- bouncers/crowdsec-custom-bouncer.yaml
- bouncers/crowdsec-blocklist-mirror.yaml
