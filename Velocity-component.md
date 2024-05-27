How to set up a velocity component for an entity. First the TOML configuration and the code below (dev friendly).

Key word : `VELOCITY`

## Set the x and y velocity
* Key word : `X`
* Key word : `Y`

Add to your toml : `VELOCITY-X = <Integer>` and `VELOCITY-Y = <Integer>`

## Example of a velocity configuration

```toml
VELOCITY-X = 2
VELOCITY-Y = 2
```

## The component structure code

``` C
typedef struct velocity_s {
    sfVector2f velocity;
    sfVector2f speed;
    sfClock *clock;
    sfClock *floor_sound;
} c_velocity_t;
```