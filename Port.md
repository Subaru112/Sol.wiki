Ports allows the Computer to communicate with connected Parts

## **Table Of Contents**
### **Properties**
- `string Port.GUID`
### **Methods**
- `void Port:GetPart(string name)`
- `void Port:GetParts(string name)`
- `void Port:Send(any data)`
### **Events**
- `Event Port.DataReceived(any data)`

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

