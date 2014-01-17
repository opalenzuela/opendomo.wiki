The filesystem is based in a standard Debian distribution, but with several modifications. First of all, instead of one disk partition, we have many:
* ramdrive
* squashFS

Also, there are some directories with very specific functions:
* **/usr/local/opendomo/** will contain all the files for [[OpenDomo]]'s applications
* **/usr/local/opendomo/bin/** to store tools, such as scripts that don't follow the service syntax
* **/usr/local/opendomo/daemons/** contains the [[Daemon]] scripts
* **/usr/local/opendomo/events/** contains the [[Event]] descriptions
* **/usr/local/opendomo/eventhandlers/** contains the eventhandler scripts
* **/usr/local/opendomo/services/** contains scripts classified by interface location, like the following:
* **/usr/local/opendomo/services/config/** all scripts shown in "Configuration" tab
* **/usr/local/opendomo/services/control/** all scripts shown in "Control" tab
* **/var/opendomo/** is a volatile directory that will contain all the files that are frequently modified. All the contents will be lost on restart.
* **/var/opendomo/cgiroot/** contains the auto-generated interface summary. CGI internal use.
* **/var/opendomo/plugins/** contains the information about installed plugins
* **/var/opendomo/tmp/** is the location for temporary files
* **/var/opendomo/log/** location for log files
* **/etc/opendomo/** is the configuration storage. All data stored here will be saved in the configuration file.

Plugins cannot store files anywhere outside the previous directories. 