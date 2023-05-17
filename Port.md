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
> Returns the GUID of the Computer attached to the Port

**Code Example**

This code will print the GUID
```lua
print(GetPort(1).GUID)
```