# Interactivity Events

| key | option type | example | notes |
| --- | --- | --- | --- |
| `onHover` | `object` | | See onHover documentation [below](https://github.com/matteobruni/tsparticles/wiki/tsParticles-Options-Interactivity-Events#on-click-event)
| `onClick` | `object` | | See onClick documentation [below](https://github.com/matteobruni/tsparticles/wiki/tsParticles-Options-Interactivity-Events#on-div-event)
| `onDiv` | `object` | | See onDiv documentation [below](https://github.com/matteobruni/tsparticles/wiki/tsParticles-Options-Interactivity-Events#on-hover-event)
| `events.resize` | `boolean` | `true` / `false` | |

## On Click Event

| key | option type | example | notes |
| --- | --- | --- | --- |
| `enable` | `boolean` | `true` / `false` | |
| `mode` | `string` <br /> `array` | `"push"` <br /> `"remove"` <br /> `"bubble"` <br /> `"pause"` <br /> `"repulse"` <br /> `"emitter"` <br /> `"absorber"` | `"emitter"` and `"absorber"` are not used by slim bundle

## On Div "Event"

| key | option type | example | notes |
| --- | --- | --- | --- |
| `enable` | `boolean` | `true` / `false` | |
| `mode` | `string` | `"repulse"` <br /> `"bubble"` | |
| `ids` | `string` <br /> `array` | a single or an array of DOM IDs | replaces the old `el` and `elementId` property |
| `type` | `string` | `"circle"` <br /> `"rectangle"` | The div shape type

## On Hover Event

| key | option type | example | notes |
| --- | --- | --- | --- |
| `enable` | `boolean` | `true` / `false` | |
| `mode` | `string` <br /> `array` | `"grab"` <br /> `"bubble"` <br /> `"repulse"` <br /> `"connect"` <br /> `["grab", "bubble"]` | the array enables all the specified modes |