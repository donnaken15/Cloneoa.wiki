Each object (as of now) has a data length of 16 bytes.

Details about an object's data can be seen [[here.|Level Files#Objects]]

## Types:
- `0x00` - [[Item|Objects#Item]]
- `0x10` - [[Entity|Objects#Entity]]
- `0x20` - [[Door|Objects#Door]]
- `0x30` - [[Sign|Objects#Sign]]

### Item:
Primarily collectible items:
- `0x00` - <img src="https://i.ibb.co/W0fRWG0/3.png"> - Gem
- `0x01` - <img src="https://i.ibb.co/y4QVfwh/4.png"> - Diamond (5 gems)
- `0x02` - <img src="https://i.ibb.co/JQ33ykW/5.png"> - Heart
- `0x03` - <img src="https://i.ibb.co/6Dw4rsb/6.png"> - Star
- `0x04` - <img src="https://i.ibb.co/K50wTXh/7.png"> - Life

### Entity:
Primarily objects that you can<br/>
pick up and throw, or hold on to:
- `0x00` - <img src="https://i.ibb.co/d7tmnR6/image.png"> - Moo
- `0x01` - <img src="https://i.ibb.co/fnDYjkG/1.png"> - Flying Moo
- `0x02` - <img src="https://i.ibb.co/7CyfjqF/8.png"> - Box
- `0x03` - <img src="https://i.ibb.co/tqSMCY5/9.png"> - Floating ball
- `0x04` - <img src="https://i.ibb.co/7bfqmg7/2.png"> - Spike Moo
- `0x05` - <img src="https://i.ibb.co/qx1GK1f/10.png"> - Copter
- `0x06` - <img src="https://i.ibb.co/80x7PMD/11.png"> - Bomb Mu

### Door:
- `0x00` - Finish door
- `0x01` - Locked door
- `0x02` - Warp (for changing screens)
- `0x03` - Pinball door<sub>lol</sub>
- `0x04` - Switch door



This may change