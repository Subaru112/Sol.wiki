If you are looking for Roblox Lua Globals then you will find them [here](https://create.roblox.com/docs/reference/engine/globals/LuaGlobals), however a few of them are disabled due to reasons.

## **Table Of Contents**
### [**Machine**](https://github.com/Subaru112/Sol/wiki/Globals#machine-1)
- [`Part Machine`](https://github.com/Subaru112/Sol/wiki/Globals#machine-1)
- [`string Machine.GUID`](https://github.com/Subaru112/Sol/wiki/Globals#string-machineguid)
- [`void Machine:Shutdown()`](https://github.com/Subaru112/Sol/wiki/Globals#void-machineshutdown)
- [`void Machine:Send(any data)`](https://github.com/Subaru112/Sol/wiki/Globals#void-machinesendany-data)
- [`event Machine.DataReceived(any data)`](https://github.com/Subaru112/Sol/wiki/Globals#event-machinedatareceivedany-data)
### [**Getting Ports**](https://github.com/Subaru112/Sol/wiki/Globals#getting-ports-1)
- [`Part GetPort(int id)`](https://github.com/Subaru112/Sol/wiki/Globals#part-getportint-id)
### [**JSON Functions**](https://github.com/Subaru112/Sol/wiki/Globals#json-functions-1)
- [`string JSONEncode(any data)`](https://github.com/Subaru112/Sol/wiki/Globals#string-jsonencodeany-data)
- [`table JSONDecode(string json)`](https://github.com/Subaru112/Sol/wiki/Globals#table-jsondecodestring-json)
### [**Misc**](https://github.com/Subaru112/Sol/wiki/Globals#misc-1)
- [`void Beep (number pitch)`](https://github.com/Subaru112/Sol/wiki/Globals#void-beepnumber-pitch)

***

# **Machine**
> Machine is the Part running the code.
### **`string Machine.GUID`**
> Returns the GUID of the Machine

**Code Example**

This code will print the GUID of the Machine
```lua
print(Machine.GUID)
```

***

### **`void Machine:Shutdown()`**
> Turns off the machine

**Code Example**

This code will turn off the Machine
```lua
Machine:Shutdown()
```

***

### **`void Machine:Send(any data)`**
> Sends Data to all other Machines that are connected to the network using Ports. Can use multiple arguments.

**Code Example**

This code will send the GUID of the Machine and a string `"Ping"` after 1 second
```lua
wait(1)
Machine:Send(Machine.GUID,"Ping")
```

***

### **`event Machine.DataReceived(any data)`**
> Fires when the Machine receives any Data that was sent using the `:Send` method.

**Code Example**

> This code is a continuation of the one from above and to see results it should be executed by a different Machine.

The code will listen for a GUID as the first argument and if it receives a string `"Ping"` as the second argument then it will generate a Beep noise.
```lua
Machine.DataReceived:Connect(function(GUID,message)
if message == "Ping" then
Beep(1)
end
end)
```

***

# **Getting Ports**
> Ports allow the Machine to access and communicate with other parts
### **`Part GetPort(int id)`**
> Returns a Port with the given ID if one is attached to the Machine.

**Code Example**

This code will return the Port with the PortID `1`
```lua
local Port1 = GetPort(1)
```

***

# **JSON Functions**
> These functions allow for converting to and from json.
### **`string JSONEncode(any data)`**
> This function will encode the data into the JSON format and return it as a string.

**Code Example**

This code will convert a table into a string in the JSON format and print it in console
```lua
local t = {
"Hello",
"Have a nice day"
}
local s = JSONEncode(t)
print(s)
```

***

### **`table JSONDecode(string json)`**
> This function will decode the string in the JSON format and return the result.

**Code Example**

This code will decode a string in the JSON format into a table and print it in console
```lua
local s = '["Hello","Have a nice day"]'
local t = JSONDecode(s)
print(t)
```

***

# **Misc**
> Misc functions
### **`void Beep(number pitch)`**
> The machine will generate a Beep noise with the given pitch.

**Code Example**

This code will generate a Beep noise with the pitch `1.5`
```lua
Beep(1.5)
```