In order to interact with the user, certain scripts (that we call Services) need to follow a certain characteristics and requirements:

1. The output format is essential, since it has to be processed by our web interface. 
2. The execution time should be minimal, otherwise it will produce delays and a poor user experience.
3. The exit values (return values) should indicate if the operation finished correctly or not.
4. The scripts must be located in one of the subdirectories in /usr/local/opendomo/services, so it will appear in the proper interface section. Tip: if stored in "syscripts", it will be accessible, but excluded from the interface listing.
5. The header of the script must include the "desc", "package" and "type" values. 
6. Output text shall be in English. 