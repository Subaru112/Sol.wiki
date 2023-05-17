Ports allows the Computer to communicate with connected Parts

## **Table Of Contents**
### [**Properties**](https://github.com/Subaru112/Sol/wiki/Port#properties-1)
- [`string Port.GUID`](https://github.com/Subaru112/Sol/wiki/Port#string-portguid)
### [**Methods**](https://github.com/Subaru112/Sol/wiki/Port#methods-1)
- [`void Port:GetPart(string name)`](https://github.com/Subaru112/Sol/wiki/Port#void-portgetpartstring-name)
- [`void Port:GetParts(string name)`](https://github.com/Subaru112/Sol/wiki/Port#void-portgetpartsstring-name)
- [`void Port:Send(any data)`](https://github.com/Subaru112/Sol/wiki/Port#void-portsendany-data)
### [**Events**](https://github.com/Subaru112/Sol/wiki/Port#events-1)
- [`Event Port.DataReceived(any data)`](https://github.com/Subaru112/Sol/wiki/Port#event-portdatareceivedany-data)

***

# **Properties**
> Special properties of the Port
### `string Port.GUID`
> Returns the GUID of the Computer attached to the Port.

**Code Example**

This code will print the GUID
```lua
print(GetPort(1).GUID)
```

***

# **Methods**
### `void Port:GetPart(string name)`
> Returns Parts in the network that have the provided name.

**Code Example**

This code will return a Switch
```lua
local switch = GetPort(1):GetPart("Switch")
```

***

### `void Port:GetParts(string name)`
> Returns all Parts in the network that have the provided name.

**Code Example**

This code will return all Switches
```lua
local switches = GetPort(1):GetParts("Switch")
```

***

### **`void Port:Send(any data)`**
> Sends Data to all other Machines that are connected. Can use multiple arguments.

**Code Example**

This code will send the GUID of the Machine and a string `"Ping"` after 1 second
```lua
wait(1)
Port:Send(Machine.GUID,"Ping")
```

***

# **Events**
### **`Event Port.DataReceived(any data)`**
> Fires when the Port receives any Data that was sent using the `:Send` method.

**Code Example**

> This code is a continuation of the one from above and to see results it should be executed by a different Machine.

The code will listen for a GUID as the first argument and if it receives a string `"Ping"` as the second argument then it will generate a Beep noise.
```lua
Port.DataReceived:Connect(function(GUID,message)
if message == "Ping" then
Beep(1)
end
end)
```