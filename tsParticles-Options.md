# **_Options_**

| property         | option type             | example                                 | notes                                                                                                                                                                                                  |
| ---------------- | ----------------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `absorbers`      | `object`                |                                         | See Absorbers options below                                                                                                                                                                            |
| `background`     | `object`                |                                         | See Background options below                                                                                                                                                                           |
| `backgroundMask` | `object`                |                                         | See Background Mask options below                                                                                                                                                                      |
| `detectRetina`   | `boolean`               | `true` / `false`                        | replaces the old `retina_detect` property                                                                                                                                                              |
| `emitter`        | `object` / `array`      |                                         | See Emitter options below, available from version 1.13.0                                                                                                                                               |
| `fpsLimit`       | `number`                | `30`                                    | _defaults to `30`_, replaces the old `fps_limit` property                                                                                                                                              |
| `interactivity`  | `object`                |                                         | See Interactivity options below                                                                                                                                                                        |
| `particles`      | `object`                |                                         | See Particles options below                                                                                                                                                                            |
| `pauseOnBlur`    | `boolean`               | `true` / `false`                        | pauses the animations when the page isn't on foreground                                                                                                                                                |
| `preset`         | `string` <br /> `array` | `"basic"` <br /> `[ "basic", "60fps" ]` | You can use this property to load one or more presets for focusing on important properties and not all config. You can find presets on `npm` [here](https://www.npmjs.com/search?q=tsparticles-preset) |

## Absorbers

This feature will be available in version 1.13.0

| key                        | option type                                                                         | example                                                                                 | notes                                                                                          |
| -------------------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `color`                    | HEX (`string`) <br /> RGB (`object`) <br /> HSL (`object`) <br /> random (`string`) | `"#0d47a1"` <br /> `{r:182, g:25, b:36}` <br /> `{h:356, s:76, l:41}` <br /> `"random"` |
| `position`                 | `object`                                                                            | `{ "x": 50, "y": 50 }`                                                                  | The position specified is not absolute, it will be used as a percent value of the canvas size. |
| `size.limit`               | `number`                                                                            | `100`                                                                                   | The absorber max radius, this value is optional                                                |
| `size.value`               | `number`                                                                            | `50`                                                                                    | The absorber radius                                                                            |
| `size.random`              | `boolean` / `object`                                                                | `true` / `false`                                                                        | If boolean it randomize the absorber size from 0 to size.value                                 |
| `size.random.enable`       | `boolean`                                                                           | `true` / `false`                                                                        | This is the alternative to pure boolean value                                                  |
| `size.random.minimumValue` | `number`                                                                            | `10`                                                                                    | This is the minimum value used in random values                                                |

## Background

| key           | option type                                                                         | example                                                                      | notes                                                                                                                                                              |
| ------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `color.value` | HEX (`string`) <br /> RGB (`object`) <br /> HSL (`object`) <br /> random (`string`) | `"#0d47a1"` <br /> `{r:182, g:25, b:36}` <br /> `{h:356, s:76, l:41}` <br /> | defaults to no color, fully transparent canvas                                                                                                                     |
| `opacity`     | number                                                                              |                                                                              | This property works with `color.value`, the `color.value` property has no alpha values, so if you don't use a `string` with alpha values set this for transparency |
| `image`       | string                                                                              |                                                                              | This property is directly set to the CSS background-image, you can use the same syntax.                                                                            |
| `position`    | string                                                                              |                                                                              | This property is directly set to the CSS background-position, you can use the same syntax.                                                                         |
| `repeat`      | string                                                                              |                                                                              | This property is directly set to the CSS background-repeat, you can use the same syntax.                                                                           |
| `size`        | string                                                                              |                                                                              | This property is directly set to the CSS background-size, you can use the same syntax.                                                                             |

## Background Mask

| key             | option type                                                                         | example                                                                                 | notes |
| --------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | ----- |
| `enable`        | `boolean`                                                                           | `true` / `false`                                                                        |
| `cover.value`   | HEX (`string`) <br /> RGB (`object`) <br /> HSL (`object`) <br /> random (`string`) | `"#0d47a1"` <br /> `{r:182, g:25, b:36}` <br /> `{h:356, s:76, l:41}` <br /> `"random"` |
| `cover.opacity` | `number`                                                                            | `0...1`                                                                                 |

## Emitters

This feature will be available in version 1.13.0

| key           | option type | example                                                                                                                                                            | notes                                                                                          |
| ------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| direction     | `string`    | `"none"` <br /> `"top"` <br /> `"top-right"` <br /> `"right"` <br /> `"bottom-right"` <br /> `"bottom"` <br /> `"bottom-left"` <br /> `"left"` <br /> `"top-left"` | The generated particles direction                                                              |
| life.count    | `number`    | `1`                                                                                                                                                                | The emitter number of times will appear                                                        |
| life.duration | `number`    | `5`                                                                                                                                                                | The emitter life duration, in seconds                                                          |
| life.delay    | `number`    | `0.1`                                                                                                                                                              | The emitter delay between any appearance                                                       |
| particles     | `object`    |                                                                                                                                                                    | See Particles options above                                                                    |
| position      | `object`    | `{ "x": 50, "y": 50 }`                                                                                                                                             | The position specified is not absolute, it will be used as a percent value of the canvas size. |
| size          | `object`    | `{ "width": 100, "height": 10 }`                                                                                                                                   | The size specified is not absolute, it will be used as a percent value of the canvas size.     |
| rate.quantity | `number`    | `1`                                                                                                                                                                | The particles generated everytime the rate event occurs                                        |
| rate.delay    | `number`    | `0.1`                                                                                                                                                              | The rate event event delay time, in seconds                                                    |

## Interactivity

| key                                       | option type             | example                                                                                                         | notes                                     |
| ----------------------------------------- | ----------------------- | --------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| `detectsOn`                               | `string`                | `"canvas", "window", "parent"`                                                                                  | replaces the old `detect_on` property     |
| `events.onHover.enable`                   | `boolean`               | `true` / `false`                                                                                                |
| `events.onHover.mode`                     | `string` <br /> `array` | `"grab"` <br /> `"bubble"` <br /> `"repulse"` <br /> `"connect"` <br /> `["grab", "bubble"]`                    | the array enables all the specified modes |
| `events.onClick.enable`                   | `boolean`               | `true` / `false`                                                                                                |
| `events.onClick.mode`                     | `string` <br /> `array` | `"push"` <br /> `"remove"` <br /> `"bubble"` <br /> `"repulse"` <br /> `"emitter"` <br /> `["push", "repulse"]` | the array enables all the specified modes |
| `events.onDiv.enable`                     | `boolean`               | `true` / `false`                                                                                                |
| `events.onDiv.mode`                       | `string` <br /> `array` | `"repulse"` <br /> `["repulse"]`                                                                                | the array enables all the specified modes |
| `events.onDiv.elementId`                  | `string`                | `repulse-div`                                                                                                   | replaces the old `el` property            |
| `events.resize`                           | `boolean`               | `true` / `false`                                                                                                |
| `events.modes.connect.distance`           | `number`                | `100`                                                                                                           |
| `events.modes.connect.radius`             | `number`                | `60`                                                                                                            |
| `events.modes.connect.lineLinked.opacity` | `number`                | `0...1`                                                                                                         |
| `events.modes.grab.distance`              | `number`                | `100`                                                                                                           |
| `events.modes.grab.lineLinked.opacity`    | `number`                | `0...1`                                                                                                         |
| `events.modes.bubble.distance`            | `number`                | `100`                                                                                                           |
| `events.modes.bubble.size`                | `number`                | `40`                                                                                                            |
| `events.modes.bubble.duration`            | `number`                | `0.4`                                                                                                           | seconds                                   |
| `events.modes.repulse.distance`           | `number`                | `200`                                                                                                           |
| `events.modes.repulse.duration`           | `number`                | `1.2`                                                                                                           | seconds                                   |
| `events.modes.push.quantity`              | `number`                | `4`                                                                                                             |
| `events.modes.remove.quantity`            | `number`                | `4`                                                                                                             |
| `events.modes.emitter`                    | `object` / `array`      |                                                                                                                 | See `Emitter` documentation below         |

## Particles

| key                              | option type                                                                                              | example                                                                                                                                                            | notes                                                    |
| -------------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------- |
| `number.value`                   | `number`                                                                                                 | `40`                                                                                                                                                               |
| `number.limit`                   | `number`                                                                                                 | `200`                                                                                                                                                              | `0` or less disables the limit                           |
| `number.density.enable`          | `boolean`                                                                                                | `true` / `false`                                                                                                                                                   |
| `number.density.area`            | `number`                                                                                                 | `800`                                                                                                                                                              |
| `color.value`                    | HEX (`string`) <br /> RGB (`object`) <br /> HSL (`object`) <br /> array (`HEX`) <br /> random (`string`) | `"#0d47a1"` <br /> `{r:182, g:25, b:36}` <br /> `{h:356, s:76, l:41}` <br /> `["#b61924", "#333333", "999999"]` <br /> `"random"`                                  |
| `shape`                          | `object`                                                                                                 |                                                                                                                                                                    | See Shape documentation below                            |
| `opacity.value`                  | `number`                                                                                                 | `0...1`                                                                                                                                                            |                                                          |
| `opacity.random`                 | `boolean` / `object`                                                                                     | `true` / `false`                                                                                                                                                   | If boolean it randomize the size from 0 to opacity.value |
| `opacity.random.enable`          | `boolean`                                                                                                | `true` / `false`                                                                                                                                                   | This is the alternative to pure boolean value            |
| `opacity.random.minimumValue`    | `number`                                                                                                 | `10`                                                                                                                                                               | This is the minimum value used in random values          |
| `opacity.animation.enable`       | `boolean`                                                                                                | `true` / `false`                                                                                                                                                   |
| `opacity.animation.speed`        | `number`                                                                                                 | `3`                                                                                                                                                                |
| `opacity.animation.minimumValue` | `number`                                                                                                 | `0...1`                                                                                                                                                            | replaces the old `opacity_min` property                  |
| `opacity.animation.sync`         | `boolean`                                                                                                | `true` / `false`                                                                                                                                                   |
| `rotate.value`                   | `number`                                                                                                 | `45`                                                                                                                                                               | angle in degrees                                         |
| `rotate.random`                  | `boolean`                                                                                                | `true` / `false`                                                                                                                                                   |
| `rotate.direction`               | `string`                                                                                                 | `clockwise` / `counterclockwise`                                                                                                                                   |
| `rotate.animation.enable`        | `boolean`                                                                                                | `true` / `false`                                                                                                                                                   |
| `rotate.animation.speed`         | `number`                                                                                                 | 5                                                                                                                                                                  |
| `rotate.animation.sync`          | `boolean`                                                                                                | `true` / `false`                                                                                                                                                   |
| `size.value`                     | `number`                                                                                                 | `50`                                                                                                                                                               |                                                          |
| `size.random`                    | `boolean` / `object`                                                                                     | `true` / `false`                                                                                                                                                   | If boolean it randomize the size from 0 to size.value    |
| `size.random.enable`             | `boolean`                                                                                                | `true` / `false`                                                                                                                                                   | This is the alternative to pure boolean value            |
| `size.random.minimumValue`       | `number`                                                                                                 | `10`                                                                                                                                                               | This is the minimum value used in random values          |
| `size.animation.enable`          | `boolean`                                                                                                | `true` / `false`                                                                                                                                                   |
| `size.animation.speed`           | `number`                                                                                                 | `3`                                                                                                                                                                |
| `size.animation.minimumValue`    | `number`                                                                                                 | `0.25`                                                                                                                                                             |
| `size.animation.sync`            | `boolean`                                                                                                | `true` / `false`                                                                                                                                                   |
| `stroke.width`                   | `number`                                                                                                 | `2`                                                                                                                                                                |
| `stroke.color`                   | HEX (`string`) <br /> RGB (`object`) <br /> HSL (`object`) <br /> random (`string`)                      | `"#0d47a1"` <br /> `{r:182, g:25, b:36}` <br /> `{h:356, s:76, l:41}` <br /> `"random"`                                                                            |
| `lineLinked.enable`              | `boolean`                                                                                                | `true` / `false`                                                                                                                                                   |
| `lineLinked.distance`            | `number`                                                                                                 | `150`                                                                                                                                                              |
| `lineLinked.color`               | HEX (`string`) <br /> RGB (`object`) <br /> HSL (`object`) <br /> random (`string`)                      | `"#0d47a1"` <br /> `{r:182, g:25, b:36}` <br /> `{h:356, s:76, l:41}` <br /> `"random"`                                                                            |
| `lineLinked.opacity`             | `number`                                                                                                 | `0...1`                                                                                                                                                            |
| `lineLinked.width`               | `number`                                                                                                 | `1.5`                                                                                                                                                              |
| `move.enable`                    | `boolean`                                                                                                | `true` / `false`                                                                                                                                                   |
| `move.speed`                     | `number`                                                                                                 | `4`                                                                                                                                                                |
| `move.direction`                 | `string`                                                                                                 | `"none"` <br /> `"top"` <br /> `"top-right"` <br /> `"right"` <br /> `"bottom-right"` <br /> `"bottom"` <br /> `"bottom-left"` <br /> `"left"` <br /> `"top-left"` |
| `move.random`                    | `boolean`                                                                                                | `true` / `false`                                                                                                                                                   |
| `move.straight`                  | `boolean`                                                                                                | `true` / `false`                                                                                                                                                   |
| `move.outMode`                   | `string`                                                                                                 | `"out"`<br /> `"destroy"` <br /> `"bounce"` <br /> `"bounce-vertical"` <br /> `"bounce-horizontal"`                                                                | out of canvas                                            |
| `move.bounce`                    | `boolean`                                                                                                | `true` / `false`                                                                                                                                                   | between particles                                        |
| `move.trail.enable`              | `boolean`                                                                                                | `true` / `false`                                                                                                                                                   |
| `move.trail.length`              | `number`                                                                                                 | `10`                                                                                                                                                               |
| `move.trail.fillColor`           | HEX (`string`) <br /> RGB (`object`) <br /> HSL (`object`) <br /> random (`string`)                      | `"#0d47a1"` <br /> `{r:182, g:25, b:36}` <br /> `{h:356, s:76, l:41}` <br /> `"random"`                                                                            |
| `move.attract.enable`            | `boolean`                                                                                                | `true` / `false`                                                                                                                                                   |
| `move.attract.rotate.x`          | `number`                                                                                                 | `3000`                                                                                                                                                             |
| `move.attract.rotate.y`          | `number`                                                                                                 | `1500`                                                                                                                                                             |

## Polygon Mask

| key              | option type                                                                         | example                                                                                 | notes                                                                                            |
| ---------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `enable`         | `boolean`                                                                           | `true` / `false`                                                                        |
| `draw.enable`    | `boolean`                                                                           | `true` / `false`                                                                        |
| `draw.lineWidth` | `number`                                                                            | `0.5`                                                                                   |
| `draw.lineColor` | HEX (`string`) <br /> RGB (`object`) <br /> HSL (`object`) <br /> random (`string`) | `"#0d47a1"` <br /> `{r:182, g:25, b:36}` <br /> `{h:356, s:76, l:41}` <br /> `"random"` |
| `position`       | `object`                                                                            | `{ "x": 50, "y": 50 }`                                                                  | The position specified is not absolute, it will be used as a percent value.                      |
| `scale`          | `number`                                                                            | 1                                                                                       |
| `type`           | `string`                                                                            | `none` <br /> `inside` <br /> `outside` <br /> `inline`                                 |
| `move.radius`    | `number`                                                                            | `10`                                                                                    |
| `url`            | `string`                                                                            | `demo/svg/deer.svg`                                                                     | this file will be downloaded with an ajax request, if it won't load you have some **XSS** issues |

## Shape

The Shape section of Particles options has been reworked a lot but for now it's still compatible with all your old configurations.

If you want to customize more you particles you should use the new syntax

| key       | option type             | example                                                                                                                                                     | notes                                               |
| --------- | ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| `type`    | `string` <br /> `array` | `"circle"` <br /> `"line"` <br /> `"edge"` <br /> `"triangle"` <br /> `"polygon"` <br /> `"star"` <br /> `"image"` <br /> `["circle", "triangle", "image"]` |
| `options` | `object`                |                                                                                                                                                             | This object is where new implementations are placed |

### Shape Options

Shape `options` is a dynamic object, is properties are the shape types, even the custom one you created (as you can read above) and the values are objects or arrays that will be used to draw the particles.

This will give us more customization, you can now specify a shape type with a `particles` property that lets you customize almost all the properties of the original object.

`shape` and `number` will be ignored for obvious reasons.

The shape types you find described above are the only implemented here, if you use an external custom shape ask the creator.

All the shapes have in common these properties

| key         | option type | example          | notes                                                                     |
| ----------- | ----------- | ---------------- | ------------------------------------------------------------------------- |
| `particles` | `object`    |                  | See Particles options above                                               |
| `fill`      | `boolean`   | `true` / `false` | Used to specify if its shape particles should be filled with color or not |
| `close`     | `boolean`   | `true` / `false` | Used to specify if its shape particles should have a closed shape         |

Below you'll find the options of some shape types that need additional properties, you can add to the object below the 3 properties above.

#### Polygon / Star

```javascript
polygon: {
  sides: 5; // the number of sides of the polygon
}
```

```javascript
star: {
  sides: 5; // the number of sides of the polygon
}
```

#### Character / Char

```javascript
character: {
    value: "*", // the text to use as particles, any string is valid, for escaping unicode char use the `\uXXXX` syntax
    font: "Verdana", // the font to use to draw the text. If the font needs an external css or javascript like FontAwesome you should include all the necessary files on your own
    style: "", // any additional css style to add to the text
    weight: "" // the css weight property, some fonts like font awesome have a specified weight, check the documentation if needed
}
```

#### Image

```javascript
image: {
    src: "http://mywebsite.com/assets/img/image.png", // any path or url to your image that will be used as a particle
    width: 100, // the pixel width of the image, you can use any value, the image will be scaled
    height: 100 // the pixel height of the image, you can use any value, the image will be scaled
}
```
