The football players which compose each team in the games in the Kick Off Series uses the sprite technique based on a sprite sheet.

The term “sprite” (similar to “spirit,” “goblin,” or “elf”) has its origins in computer graphics, in which it described a graphic object blended with a 2-D or 3-D scene through graphics hardware. Because the complexity of video games has continually increased, there was a need for smart techniques that could deal with detailed graphic objects while keeping game-play flowing. One of the techniques developed saw sprites being plugged into a master grid (see the image below), then later pulled out as needed by code that mapped the position of each individual graphic and selectively painted it on the screen.

The following "sprite sheet" image shows a complete cycle of a football player running 8 directions. Each box contains a frame of animation. When these frames are shown sequentially over a period of time, they appear as an animated image.

The sprite sheet size is 320 x 176 pixels, each tile is 16 x 16 pixels. Which gives 20 x 11 tiles.
64 first tiles, 8 tiles animation per direction, are for the running animation.

![style1a](https://github.com/ssenegas/kickoff/blob/master/android/assets/entities/style1a.png)
