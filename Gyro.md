Gyro is a part that can be configured to face towards a specified vector/angle

## **Table Of Contents**
### [**Methods**](https://github.com/Subaru112/Sol/wiki/Gyro#methods-1)
- [`void Gyro:LookAtVector(Vector3 position)`](https://github.com/Subaru112/Sol/wiki/Gyro#void-gyrolookatvectorvector3-position)
- [`void Gyro:LookAtAngle(CFrame angles)`](https://github.com/Subaru112/Sol/wiki/Gyro#void-gyrolookatanglecframe-angles)

***

# **Methods**
### `void Gyro:LookAtVector(Vector3 position)`
> Makes the Gyro point at a Vector (position)

**Code Example**

This code will cause the Gyro to look at the position `0, 0, 0`
```lua
local gyro = GetPort(1):GetPart("Gyro")
gyro:LookAtVector(Vector3.new(0,0,0))
```

***

### `void Gyro:LookAtAngle(CFrame angles)`
> Makes the Gyro point at a certain Angle

**Code Example**

This code will cause the Gyro to point towards the angle `0, 45, 0`
```lua
local gyro = GetPort(1):GetPart("Gyro")
gyro:LookAtAngle(CFrame.Angles(0,math.rad(45),0))
```