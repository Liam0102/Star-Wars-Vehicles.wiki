To add Lightspeed to a vehicle you only need to add the following line to ENT:Initialize:

`self.HasLightspeed = true;`

But make sure to do this before the line:

`self.BaseClass.Initialize(self);`

You can further customize Lightspeed with the following variables:

`self.LightSpeedChargeTime = 3; // This is the time between starting lightspeed and actually warping.`

`self.LightspeedDelay = 20; // The time between lightspeed activations`