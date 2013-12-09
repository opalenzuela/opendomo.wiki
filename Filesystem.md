The filesystem is based in a standard Debian distribution, but with several modifications. First of all, instead of one disk partition, we have many:
* ramdrive
* squashFS

Also, there are some directories with very specific functions:
* **/usr/local/opendomo/** will contain all the files for OpenDomo's applications, like scripts.
* **/var/opendomo/** is a volatile directory that will contain all the files that are frequently modified, like logs, PID files, pipes to devices, etc.
* **/etc/opendomo/** is the configuration storage. All data stored here will be saved in the configuration file.
