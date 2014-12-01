Services are simple programs that perform concrete operations on the [[OpenDomo]] system. They are very important because they become the main entry point for human interaction in a different levels.

## Interface
One of the most important features of the **services** is the construction of the [[interface]]. Using a very simple syntax, based on keywords and tabulations, the CGI is able to process it and generate a complex HTML5 interface with a rich user experience. In the [[interface]] page all these possibilities are explained with full detail.

## Requirements
In order to interact with the user, certain scripts (that we call Services) need to follow a certain characteristics and requirements:

1. The output format is essential, since it has to be processed by our web interface. 
2. The execution time should be minimal, otherwise it will produce delays and a poor user experience.
3. The exit values (return values) should indicate if the operation finished correctly or not.
4. The scripts must be located in one of the subdirectories in /usr/local/opendomo/services, so it will appear in the proper interface section. Tip: if stored in "syscripts", it will be accessible, but excluded from the interface listing.
5. The header of the script must include the following format:

>        #!/bin/sh
>        #desc:[Name of the script]
>        #package:[package code]
>        #type:[local|redundant|multiple]

6. If the script can be executed by user profiles, it will need to have a "group" header with "users" value.
7. Output text shall be in English. 
8. Script names are given in CamelCase format. Do not use punctuation in the names or special characters.

## Guidelines
For the sake of maintainability, it's recommended to follow some best practices that will make the code of all different projects more uniform. 

1. Use comments wisely: 

>     # Use this format to comment the purpose of the following line
>     ## This format is understood as a part of the explanation of the script's 
>     ## objectives, so you can use multiple lines, since they will be extracted
>     ## automatically when generating doc pages.

2. If you are expecting to have some special type of interaction (drag&drop, long press, etc) use TIP blocks to inform the user about it.