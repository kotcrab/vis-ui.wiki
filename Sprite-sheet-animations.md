_This article applies to VisEditor 0.3.3 and newer_

VisEditor supports sprite sheet animations. VisEditor sprite sheets are texture atlases packaged by [libGDX Texture Packer](https://github.com/libgdx/libgdx/wiki/Texture-packer). You must use following file naming conventions: `animationName_FrameNumber` eg. `attack_1`, `attack_2`, `attack_3`, `runLeft_1` etc. Make sure you package atlas with `indexes` option enabled.

#### Adding sprite sheet animation to scene

1. Package texture atlas and add it to assets directory. Checkout [[Adding assets to your project]] for more details.
2. In content browser find your atlas and double click it.
3. Add any region from atlas to scene by dragging it.
4. Select Entity and in `Entity Properties` window press `Add Component` and add `VisSpriteAnimation`
5. In component settings you can set active animation (animation list will be automatically created from texture atlas contents), frame duration, play mode and other settings. You can also preview animation in editor, note that if you selected play mode which is not looping VisEditor will ignore it and preview will be looped.

#### Manipulating from code (libGDX runtime)
You can access `VisSpriteAnimation` component which allows to control animation properties. 

To change active animation: `spriteAnim.setAnimationName("attack")`, you can change play mode, frame duration and others methods.

Animation are controlled by `SpriteAnimationUpdateSystem` system which can be disabled in `SceneConfig`. If `SpriteAnimationUpdateSystem` is enabled then `spriteAnim#updateTimer()` will be called for you. 

If for some reason you need to access animation keyframes as texture regions that system provides method to obtain `SpriteSheetHelper` from Entity asset. `SpriteSheetHelper` can give you list of available animations and get animation key frames.

If animation is in non-looping mode, you can use `spriteAnim#resetTimer()` to restart animation.