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

Another version that targets tiles directly, you'll need to figure out your tile names:
```
let token1 = canvas.drawings.get("mMa1oXBgiu4NZtcq")
let token2 = canvas.drawings.get("zEwVmZ4ByRE5uDYm")
let token3 = canvas.drawings.get("zU6rNZriEQNvRWA3")

new Sequence()
   .animation()
     .on(token1)
     .rotateIn(218, 2000,{ease: "linear"})
   .animation()
     .on(token2)
     .rotateIn(142, 2000,{ease: "linear"})
   .animation()
     .on(token3)
     .rotateIn(233, 2000,{ease: "linear"})
   .play();
```