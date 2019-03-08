`#I`  
`G.BTX 0 0 0 1 1 1 3 8 16 6`  
`G.FDR 0 0 7 8 1 2 3 8`  

`#8`  
`J + / G.BTNI 16 A; K G.BTNX`  
`IF G.BTNV: P J BSET P J K`  
`ELSE: P J BCLR P J K`  
`A * G.FDRN 6`  
`L 0 95: $ 7`  

`#7`  
`K + A / I 16`  
`G.BTN.V I BGET P K WRP I 0 15`  