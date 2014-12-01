You can improve the [[OpenDomo]] experience by installing new plugins with additional features, for instance the following:

 - Voice Recognition: https://github.com/loureiromahia/OpenDomo_VR
 - Developer tools: https://github.com/opalenzuela/opendomo-devel
 - Future Web interface: https://github.com/opalenzuela/opendomo-cgi

## Creating new plugins
### Pre-requirements
1. A plugin must be **platform-independent**. This means that it can use any standard library or binary (as far as they are available in the default repositories) but the own logic must be coded in interpreted language, such as shellscript, python or perl.

2. A plugin must be **self-contained**. This means that it cannot have dependencies with other plugins, or it must be able to deal with them without raising unhandled errors.

3. A plugin must respect the use of each directory specified in the [[Filesystem]] page.

### Creating a plugin
In order to improve the development speed, we recommend to open a new repository (for instance in Github) for each plugin. In this way, tasks, milestones, bugs and features will be easy to track and maintain. You can do it yourself following these simple steps:

1. Create an empty repository, with a descriptive name (it's useful to add "opendomo-" as a prefix; it will help us to track them!). The first file to commit should be a README file, explaining the objectives of the plugin. After this, you can already notify us about your idea!
2. Prepare the [[Filesystem]] structure: you will need, the usr/local/opendomo and var/opendomo directories. If you have some files that needs to be processed before packaging, use a src/ directory for that. This one shouldn't be included in the plugin package.
3. Create the packaging scripts, with the names: mkpkg.sh and build.bat. The contents of this script, as you can see in the existent plugin pages, it's essentially a call to the "tar" command in Linux systems or 7z.exe in Windows.
4. At this point, you can start creating any [[Service]] or [[Daemon]] required for your plugin.
5. Finally, invoke the **mkpkg.sh** script to pack the file, and publish it in the releases section of your project repository.

