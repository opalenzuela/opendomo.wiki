##Forms
Taking as an example the Network Configuration [[service]], we can see the first type of interface available:

     #> Network interface configuration
     form:configLocalNetwork.sh
             mode    Mode    list[static:static,dhcp:DHCP client]    dhcp
             ip      IP      text
             mask    Netmask text
             gw      Gateway text
             dns     DNS server      text

The first line, preceded with a "#>", will render a **legend** element for the form. Only one per form is accepted, so the second time we declare one, it will overwrite the first one.

The second line is defining the **type of interface** that will be rendered. In this case, it's a "form", and its contents will be posted to the configLocalNetwork.sh service. 

The following lines are fields in the form, organized in columns separated by "tabs": 

1. the first column defines the field code. When the user submits the form, an environment variable named as the code (in the example will be $mode, $ip, $mask, $gw and $dns) will contain the selected value.

2. the second column is the caption used for the field

3. the third one is possibly the most important, since it defines the [[field type]]. This could be hidden, a list, e-mail, text field, etc. 

4. the fourth and last column will contain the current value of the field. This is optional and it can be empty.


## Lists
Another important way to present information is by using lists. The format is quite similar to the one used in forms, but the rendering is significantly different:

    #> Contents of [Control]
    list:list.sh    listview
        -listControlPorts.sh   List controllers         sh_file
        -setSystemState.sh     Change state     sh_file
        -startAction.sh        Start action     sh_file
        -viewCameras.sh        View cameras     sh_file
        -viewMap.sh    View map         sh_file

Again the organization is in columns, and we have the first two lines with the **legend** and the **type of interface**, in this case, "list". Also, we have a subtype of interface defined, that could take one of these values: 

1. **listview**: (default value) normal list with one column
2. **detailed**: list with two columns
3. **iconlist**: view in square-shaped icons

The contents of the list are again separated by columns, being the first one the unique ID of the row, the second one the primary caption, the third one the type and the fourth will contain extended information about the item.

From the interaction point of view, when clicking on one of the items listed, the ID will be sent as the only parameter to the [[service]], with some exceptions. 

1. If the ID is preceded by "./", it will be used as URI instead of sending it as ID. This is an exceptional behavior of the "list.sh" script.
2. If the list uses "selectable" as subtype (complementary to listview, detailed and iconlist) multiple selection is allowed, so selected items will be sent as several parameters instead of one.
