The Part class, contains changeable and read-only values.
Pro tip: :Configure method is not needed for configuring part values, you can directly access them like a table!

**Code Example**

```lua
local switch = GetPort(1):GetPart("Switch")
switch.SwitchState = true
print(switch.SwitchState)
```

## **Table Of Contents**
### **Properties**
- `string Part.Name`
- `number Part.Health`
- `number Part.Temperature`
- `number Part.Transparency`
- `Color3 Part.Color`
- `bool Part.Anchored`
- `Vector3 Part.Size`
### **Methods**
- `void Part:Configure(array configuration)`
- `void Part:Trigger()`
### **Events**
- `Event Part.Triggered()`

***

# **Properties**