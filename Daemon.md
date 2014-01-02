**Daemons**, according to the Linux/Unix jargon, are programs that are active in the background, and we cannot see directly any output. We can, however, invoke them and cast them away when we don't need their service anymore. 

In [[OpenDomo OS]] we store these files under /usr/local/opendomo/daemons, and they must obbey the basic LSB syntax. This means that we must be able to activate the daemon by:

{scriptname} start

We must be able to deactivate by:

{scriptname} stop

We can restart the daemon by:

{scriptname} restart

Or we can see the state of it by:

{scriptname} status