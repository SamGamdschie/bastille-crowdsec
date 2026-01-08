# bastille-crowdsec
This BastilleBSD Template installs  Crowdsec (Local API) as Decision Database / Processor for other jails and host.
It's designed to run with a bouncer for PF on the host system. Any process in any jail can use this service to protect itself against malicious traffic.

The master service ensures that all different services send their data to the Crowdsec API, so that a consistent decision can be made.
See Crwodsec Documentation at https://doc.crowdsec.net/u/user_guides/multiserver_setup for details.
