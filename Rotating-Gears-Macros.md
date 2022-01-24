One working example of the rotating gears macro using the Sequencer Module:
```
let token1 = canvas.tokens.placeables.find(t => t.data.name === "TorGear1"); 
let token2 = canvas.tokens.placeables.find(t => t.data.name === "TorGear2"); 
let token3 = canvas.tokens.placeables.find(t => t.data.name === "TorGear3");

new Sequence()
    .sound("Audio/Sounds/gears_of_hate_2_15s.mp3")
    .animation()
        .on(token1)
        .rotateIn(token1.data.rotation + 72, 2000,{ease: "easeInOutCubic",delay: -1000})
    .animation()
        .on(token2)
        .rotateIn(token2.data.rotation - 72, 2000,{ease: "easeInOutCubic",delay: -250})
    .animation()
        .on(token3)
        .rotateIn(token3.data.rotation + 72, 2000,{ease: "easeInOutCubic",delay: -250})
    .play();
```