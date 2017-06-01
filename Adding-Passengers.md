To add passengers you need to set a few variables. First you need to tell the base that you have seats:

`self.HasSeats = true;`

Then you need to set the position, angles and exit position of the seats like so (DO NOT CHANGE THE LAYOUT OR NAME OF THE TABLE):

`self.SeatPos = {`
`{self:GetPos(),self:GetAngles(),Vector(0,0,0)}`
`};`

The format is Position of Seat, Angle of Seat and Exit Position relative to vehicle. If the latter is not set it assumes 0,0,0.

Make sure to do this in ENT:Initialize and before the line:

`self.BaseClass.Initialize(self)`