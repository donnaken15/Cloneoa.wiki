### In depth explanation of KLO files, a.k.a what you play in this engine
In a hex editor, this is what you may see
```
     | 00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F
-----+-------------------------------------------------
0000 | AC 1E 00 00 00 11 00 00 00 00 00 00 00 00 00 00
0010 | 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
0020 | 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
0030 | 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
```

## Header (0x10)
`0x00-0x01` - Magic number (AKLE<sub>i tried</sub>)<br/>
`0x02-0x03` - File version<br/>
`0x04` - Level type<br/>
`0x05` - Music and theme ID<br/>
`0x06-0x07` - Unused<br/>
`0x08-0x0F` - 32 bit Start Position POINT<br/>

## Objects
`0x00` - HIBYTE: Type, LOBYTE: Type of type<sub>lol</sub><br/>
For a list of objects and types, see [[Objects]]<br/>
`0x01` - Properties<br/>
`0x02-0x07` - Unused yet<br/>
`0x08-0x0F` - 32 bit Position POINT<br/>