`#I`  
`G.BTX 0 0 0 1 1 1 3 8 16 6`  
`G.FDR 0 0 7 8 1 2 3 8`  

**1** - Create 96 buttons, starting at the id `0`, top left (x `0`, y `0`), size of `1` by `1`, latching, `3` brightness when off, triggering script `8`, `16` columns, `6` rows.  
**2** - Create a fader, id `0`, in the bottom left of the grid (x `0`, y `7`), `8` buttons wide, `1` button tall, `2` is the fader type (coarse, horizontal dot), `3` brightness when off, triggering script `8`


`#8`  
`J + / G.BTNI 16 A; K G.BTNX`  
`IF G.BTNV: P J BSET P J K`  
`ELSE: P J BCLR P J K`  
`A * G.FDRN 6`  
`L 0 95: $ 7`  

`#7`  
`K + A / I 16`  
`G.BTN.V I BGET P K WRP I 0 15`  