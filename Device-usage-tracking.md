# Track usage
Now that Networkdetectz is running, it is also possible to track the usage for a device.
Just a create a new virtual device of type 'Counter', for example 'Television watching', with IDX 123   
Because the TV has been automatically detected and it is named 'Television' in Domoticz, you can create a LUA script:  
Note: the trigger for this script must be set to **TIME**

    commandArray = {}

    if (otherdevices['Television'] == 'On'  )
    then

    counter = otherdevices_svalues['Television watching']
    
    counter = tonumber(counter)
    counter = counter + 1
    commandArray['UpdateDevice']='123|0|'..tostring(counter)

    end    

    return commandArray


