How to set up a animation component for an entity. First the TOML configuration and the code below (dev friendly).

Key word : `ANIMATION`

## Animation without direction
> Key word : `STATIC`
* Key word : `RECT`
* Key word : `X_ADD`
* Key word : `NB_FRAME`
* Key word : `SPEED`

Add to your toml :
* `ANIMATION-STATIC-RECT = <ArrayInteger>`
* `ANIMATION-STATIC-X_ADD = <Integer>`
* `ANIMATION-STATIC-NB_FRAME = <Integer>`
* `ANIMATION-STATIC-SPEED = <Integer>`

## Animation with direction
> Key word : `LEFT` AND `RIGHT` AND `DOWN` AND `UP` AND `STATIC`

Add to your toml : 
* `ANIMATION-LEFT-RECT = <ArrayInteger>`
* `ANIMATION-LEFT-X_ADD = <Integer>`
* `ANIMATION-LEFT-NB_FRAME = <Integer>`
* `ANIMATION-LEFT-SPEED = <Integer>`
* _[...Other directions...]_
* `ANIMATION-STATIC-RECT = <ArrayInteger>`
* `ANIMATION-STATIC-X_ADD = <Integer>`
* `ANIMATION-STATIC-NB_FRAME = <Integer>`
* `ANIMATION-STATIC-SPEED = <Integer>`

## Example of a animation with direction configuration

```toml
ANIMATION-STATIC-RECT = [ 0, 0, 64, 64]
ANIMATION-STATIC-X_ADD = 64
ANIMATION-STATIC-NB_FRAME = 60
ANIMATION-STATIC-SPEED = 16666
ANIMATION-LEFT-RECT = [ 0, 0, 64, 64]
ANIMATION-LEFT-X_ADD = 64
ANIMATION-LEFT-NB_FRAME = 60
ANIMATION-LEFT-SPEED = 16666
ANIMATION-UP-RECT = [ 0, 0, 64, 64]
ANIMATION-UP-X_ADD = 64
ANIMATION-UP-NB_FRAME = 60
ANIMATION-UP-SPEED = 16666
ANIMATION-RIGHT-RECT = [ 0, 0, 64, 64]
ANIMATION-RIGHT-X_ADD = 64
ANIMATION-RIGHT-NB_FRAME = 60
ANIMATION-RIGHT-SPEED = 16666
ANIMATION-DOWN-RECT = [ 0, 0, 64, 64]
ANIMATION-DOWN-X_ADD = 64
ANIMATION-DOWN-NB_FRAME = 60
ANIMATION-DOWN-SPEED = 16666
```

## Example of a animation without direction configuration

```toml
ANIMATION-STATIC-RECT = [ 0, 0, 64, 64]
ANIMATION-STATIC-X_ADD = 64
ANIMATION-STATIC-NB_FRAME = 60
ANIMATION-STATIC-SPEED = 16666
```

## The component structure code

``` C
struct anim_data {
    sfIntRect rect;
    int x_add;
    int y_add;
    int current_frame;
    int nb_frame;
    int next_line_frame;
    int speed;
};

typedef enum direction {
    LEFT = 0,
    UP,
    RIGHT,
    DOWN,
    END_DIRECTION
} direction_t;

typedef struct animation_component {
    struct anim_data static_anim;
    direction_t direction;
    struct anim_data multidir_anim[END_DIRECTION];
    sfClock *clock;
} c_animation_t;
```