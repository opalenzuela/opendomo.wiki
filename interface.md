##Forms
Taking as an example the Network Configuration [[service]], we can see the first type of interface available:

     #> Network interface configuration
     form:configLocalNetwork.sh
             mode    Mode    list[static:static,dhcp:DHCP client]    dhcp
             ip      IP      text
             mask    Netmask text
             gw      Gateway text
             dns     DNS server      text

The first line, preceded with a "#>", will render a legend element for the form. Only one per form is accepted, so the second time we declare one, it will overwrite the first one.

The second line is defining the type of interface that will be rendered. In this case, it's a "form", and its contents will be posted to the configLocalNetwork.sh service. 

The following lines are fields in the form, organized in columns separated by "tabs": 

1. the first column defines the field code. When the user submits the form, an environment variable named as the code (in the example will be $mode, $ip, $mask, $gw and $dns) will contain the selected value.

2. the second column is the caption used for the field

3. the third one is possibly the most important, since it defines the [[field type]]. This could be hidden, a list, e-mail, text field, etc. 

4. the fourth and last column will contain the current value of the field. This is optional and it can be empty.