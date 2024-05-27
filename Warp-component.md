How to set up a warp component for an entity. First the TOML configuration and the code below (dev friendly).

Key word : `WARP`

## Set the warp sound
Key word : `SOUND`

The path to the sound file.

Add to your toml : `WARP-SOUND = <"PATH">`

## Set the x and y arrival coordinates
* Key word : `X`
* Key word : `Y`

Add to your toml : `WARP-X = <Integer>` and `WARP-Y = <Integer>`

## Example of a warp configuration

```toml
WARP-X = 3660
WARP-Y = 270
WARP-SOUND = "./assets/sounds/door.wav"
```

## The component structure code

``` C
typedef struct warp_s {
    sfVector2f warp;
    sfSoundBuffer *buffer;
    sfSound *sound;
} c_warp_t;
```