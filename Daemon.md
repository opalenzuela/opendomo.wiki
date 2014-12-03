**Daemons**, according to the Linux/Unix jargon, are programs that are active in the background, and we cannot see directly any output. We can, however, invoke them and cast them away when we don't need their service anymore. 

In [[OpenDomo]] we store these files under /usr/local/opendomo/daemons, and they must obbey the basic LSB syntax. This means that we must be able to activate the daemon by:

    {scriptname} start

We must be able to deactivate by:

    {scriptname} stop

We can restart the daemon by:

    {scriptname} restart

Or we can see the state of it by:

    {scriptname} status

## Requirements

1. If we execute {scriptname} start and the daemon is already started, it should exit with a controlled return value instead of starting another instance of the daemon
2. Daemon's output should be limited to the LSB standard (see examples)

## Return values 
Apart from the standard output, return values are very important to provide information about the daemon status. For instance, exiting with code zero to start, stop or restart commands will indicate that operation was successful. Executing a stop command on an already stopped daemon will return an error code different than zero (2 is recommended). 

In the case of status command, it will return zero if the daemon is on, 1 if it's not. This is very useful to check if a daemon is active from a [[service]] that use them.