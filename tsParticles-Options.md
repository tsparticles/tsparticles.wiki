# **_Options_**

| property         | option type             | example                                 | notes                                                                                                                                                                                                  |
| ---------------- | ----------------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `absorbers`      | `object` / `array`                |                                         | See Absorbers options [here](https://github.com/matteobruni/tsparticles/wiki/tsParticles-Options-Absorbers)                                                                                                                                                                            |
| `background`     | `object`                |                                         | See Background options [here](https://github.com/matteobruni/tsparticles/wiki/tsParticles-Options-Background)                                                                                                                                                                           |
| `backgroundMask` | `object`                |                                         | See Background Mask options [here](https://github.com/matteobruni/tsparticles/wiki/tsParticles-Options-Background-Mask) |
| `detectRetina`   | `boolean`               | `true` / `false`                        | replaces the old `retina_detect` property                                                                                                                                                              |
| `emitters`        | `object` / `array`      |                                         | See Emitter options [here](https://github.com/matteobruni/tsparticles/wiki/tsParticles-Options-Emitters)                                                                                                                                                                              |
| `fpsLimit`       | `number`                | `30`                                    | _defaults to `30`_, replaces the old `fps_limit` property                                                                                                                                              |
| `interactivity`  | `object`                |                                         | See Interactivity options [here](https://github.com/matteobruni/tsparticles/wiki/tsParticles-Options-Interactivity)                                                                                                                                                                        |
| `particles`      | `object`                |                                         | See Particles options [here](https://github.com/matteobruni/tsparticles/wiki/tsParticles-Options-Particles)                                                                                                                                                                            |
| `pauseOnBlur`    | `boolean`               | `true` / `false`                        | pauses the animations when the page isn't on foreground                                                                                                                                                |
| `preset`         | `string` <br /> `array` | `"basic"` <br /> `[ "basic", "60fps" ]` | You can use this property to load one or more presets for focusing on important properties and not all config. You can find presets on `npm` [here](https://www.npmjs.com/search?q=tsparticles-preset) |

## Polygon Mask

| key              | option type                                                                         | example                                                                                 | notes                                                                                            |
| ---------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `enable`         | `boolean`                                                                           | `true` / `false`                                                                        |                                                                                                  |
| `draw.enable`    | `boolean`                                                                           | `true` / `false`                                                                        |                                                                                                  |
| `draw.lineWidth` | `number`                                                                            | `0.5`                                                                                   |                                                                                                  |
| `draw.lineColor` | HEX (`string`) <br /> RGB (`object`) <br /> HSL (`object`) <br /> random (`string`) | `"#0d47a1"` <br /> `{r:182, g:25, b:36}` <br /> `{h:356, s:76, l:41}` <br /> `"random"` |                                                                                                  |
| `position`       | `object`                                                                            | `{ "x": 50, "y": 50 }`                                                                  | The position specified is not absolute, it will be used as a percent value.                      |
| `scale`          | `number`                                                                            | 1                                                                                       |                                                                                                  |
| `type`           | `string`                                                                            | `none` <br /> `inside` <br /> `outside` <br /> `inline`                                 |                                                                                                  |
| `move.radius`    | `number`                                                                            | `10`                                                                                    |                                                                                                  |
| `url`            | `string`                                                                            | `demo/svg/deer.svg`                                                                     | this file will be downloaded with an ajax request, if it won't load you have some **XSS** issues |

## Shape

The Shape section of Particles options has been reworked a lot but for now it's still compatible with all your old configurations.

If you want to customize more you particles you should use the new syntax

| key       | option type             | example                                                                                                                                                     | notes                                               |
| --------- | ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| `type`    | `string` <br /> `array` | `"circle"` <br /> `"line"` <br /> `"edge"` <br /> `"triangle"` <br /> `"polygon"` <br /> `"star"` <br /> `"image"` <br /> `["circle", "triangle", "image"]` |                                                     |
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
