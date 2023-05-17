Gyro is a part that can be configured to face towards a specified vector/angle

## **Table Of Contents**
### **Methods**
- `void Gyro:LookAtVector(Vector3 position)`
- `void Gyro:LookAtAngle(CFrame angles)`

***

# **Methods**
### ``void Gyro:LookAtVector(Vector3 position)`
> Makes the Gyro point at a Vector (position)

**Code Example**

This code will cause the Gyro to look at the position `0, 0, 0`
```lua
local gyro = GetPort(1):GetPart("Gyro")
gyro:LookAtVector(Vector3.new(0,0,0))
```