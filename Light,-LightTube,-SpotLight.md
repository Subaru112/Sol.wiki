All of these parts shine a light.

## **Table Of Contents**
### [**Methods**](https://github.com/Subaru112/Sol/wiki/Light,-LightTube,-SpotLight#methods-1)
- [`void Light:SetLightColor(Color3 color)`](https://github.com/Subaru112/Sol/wiki/Light,-LightTube,-SpotLight#void-lightsetlightcolorcolor3-color)
- [`Color3 Light:GetLightColor()`](https://github.com/Subaru112/Sol/wiki/Light,-LightTube,-SpotLight#color3-lightgetlightcolor)

***

# **Methods**
### `void Light:SetLightColor(Color3 color)`
> Sets the light's Color.

**Code Example**

This code will make the light change it's Color like a gaming keyboard
```lua
local H = 0
local light = GetPort(1):GetPart("Light")
while true do
local x = task.wait()
H+=1/360*x*25
if H >= 1 then
H = 0
end
light:SetLightColor(Color3.fromHSV(H,1,1))
end
```

***

### `Color3 Light:GetLightColor()`
> Returns the Color of the Light.

**Code Example**

This code will print the light's Color
```lua
print(GetPort(1):GetPart("Light"):GetLightColor())
```