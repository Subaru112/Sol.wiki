The Part class, contains changeable and read-only values.
Pro tip: :Configure method is not needed for configuring part values, you can directly access them like a table!

**Code Example**

```lua
local switch = GetPort(1):GetPart("Switch")
switch.SwitchState = true
print(switch.SwitchState)
```

## **Table Of Contents**
### [**Properties**](https://github.com/Subaru112/Sol/wiki/Part#properties-1)
- [`string Part.Name`](https://github.com/Subaru112/Sol/wiki/Part#string-partname)
- [`number Part.Health`](https://github.com/Subaru112/Sol/wiki/Part#number-parthealth)
- [`number Part.Temperature`](https://github.com/Subaru112/Sol/wiki/Part#number-parttemperature)
- [`number Part.Transparency`](https://github.com/Subaru112/Sol/wiki/Part#number-parttransparency)
- [`Color3 Part.Color`](https://github.com/Subaru112/Sol/wiki/Part#color3-partcolor)
- [`bool Part.Anchored`](https://github.com/Subaru112/Sol/wiki/Part#bool-partanchored)
- [`Vector3 Part.Size`](https://github.com/Subaru112/Sol/wiki/Part#vector3-partsize)
### [**Methods**](https://github.com/Subaru112/Sol/wiki/Part#methods-1)
- [`void Part:Configure(array configuration)`](https://github.com/Subaru112/Sol/wiki/Part#void-partconfigurearray-configuration)
- [`void Part:Trigger()`](https://github.com/Subaru112/Sol/wiki/Part#void-parttrigger)
### [**Events**](https://github.com/Subaru112/Sol/wiki/Part#events-1)
- [`Event Part.Triggered()`](https://github.com/Subaru112/Sol/wiki/Part#event-parttriggered)

***

# **Properties**
> Properties of the Part
### **`string Part.Name`**
> Returns the Name of the Part

***

### **`number Part.Health`**
> Returns the Health of the Part

***

### **`number Part.Temperature`**
> Returns the Temperature of the Part

***

### **`number Part.Transparency`**
> Returns the Transparency of the Part

***

### **`Color3 Part.Color`**
> Returns the Color of the Part

***

### **`bool Part.Anchored`**
> Returns the Anchored property of the Part

***

### **`Vector3 Part.Size`**
> Returns the Size of the Part

***

# **Methods**
> Methods of the Part
### **`void Part:Configure(array configuration)`**
> Configures the Part's values (ps, this method doesn't need to be used, check top of the page)

**Code Example**

This code will turn on a Switch
```lua
local switch = GetPort(1):GetPart("Switch")
switch:Configure({SwitchState = true})
```

***

### **`void Part:Trigger()`**
> Triggers the Part

**Code Example**

This code will trigger an Indicator
```lua
local ind = GetPort(1):GetPart("Indicator")
ind:Trigger()
```

***

# **Events**
> Events of the Part
### **`Event Part.Triggered()`**
> Fires when the Part is Triggered

**Code Example**

This code will generate a Beep noise when a Button is Triggered
```lua
local button = GetPort(1):GetPart("Button")
button.Triggered:Connect(function()
Beep(1)
end)
```