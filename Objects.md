Each object (as of now) has a data length of 16 bytes.

Details about an object's data can be seen [[here.|Level Files#Objects]]

## Types:
- `0x00` - [[Item|Objects#Item]]
- `0x10` - [[Entity|Objects#Entity]]
- `0x20` - [[Door|Objects#Door]]
- `0x30` - [[Sign|Objects#Sign]]
- `0xE0` - [[Back|Objects#Back]]
- `0xF0` - [[Fore|Objects#Fore]]

### Item:
Primarily collectible items:
- `0x00` - Gem
- `0x01` - Diamond (5 gems)
- `0x02` - Heart
- `0x03` - Star
- `0x04` - Life

### Entity:
Primarily objects that you can<br/>
pick up and throw, or hold on to:
- `0x00` - "Mu"
- `0x01` - Flying Mu
- `0x02` - Box
- `0x03` - Floating ball
- `0x04` - Spiky enemy
- `0x05` - Copter
- `0x06` - Bomb enemy

### Door:
- `0x00` - Finish door
- `0x01` - Locked door
- `0x02` - Warp (for changing screens)
- `0x03` - Pinball door<sub>lol</sub>
- `0x04` - Switch door

### Fore:
- `0x00` - Ground
- `0x01` - Damage
- `0x02` - Turbulance
- `0x03` - Switch
- `0x04` - Temporary platform
- `0x05` - Balance springs
- `0x06` - Breakable box
- `0x07` - Explosion redirection box
- `0x08` - Shrink/grow box



This may change