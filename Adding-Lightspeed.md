To add Lightspeed to a vehicle you only need to add the following line to ENT:Initialize:

`self.HasLightspeed = true;`

But make sure to do this before the line:

`self.BaseClass.Initialize(self);`