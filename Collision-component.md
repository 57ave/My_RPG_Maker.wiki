How to set up a collision for an entity. First the TOML configuration and the code below (dev friendly).

Key word : `COLLISION`

## Set the type
Key word : `TYPE`

Type:
- CIRCLE : 0
- RECTANGLE : 1

Add to your toml : `POSITION-TYPE = <TYPE>`

## Set the size
- Key word : `RADIUS` (CIRCLE) _Integer_
- Key word : `WIDTH` (RECTANGLE) _Integer_
- Key word : `HEIGHT` (RECTANGLE) _Integer_

Add to your toml : `POSITION-<CIRCLE/RECTANGLE> = <radius/width/height>`

## Set the information
- Key word : `OFFSET_X` _Integer_
- Key word : `OFFSET_Y` _Integer_
- Key word : `WALL` _0 OR 1_

Add to your toml : `POSITION-<OFFSET_X/OFFSET_Y/WALL> = <offset_x/offset_y/wall>`

## Example of a collision configuration

```toml
COLLISION-TYPE = 1
COLLISION-WIDTH = 60
COLLISION-HEIGHT = 42
COLLISION-OFFSET_X = 15
COLLISION-OFFSET_Y = 25
COLLISION-WALL = 1
```

## The component structure code

``` C
typedef enum collision_type_e {
    CIRCLE = 0,
    RECTANGLE,
    LAST_COLLISION_TYPE
} collision_type_t;

typedef union collision_size_u {
    int radius;
    sfFloatRect rect;
} collision_size_t;

typedef union collision_shape_u {
    sfCircleShape *circle;
    sfRectangleShape *rectangle;
} collision_shape_t;

typedef struct collision_component {
    collision_type_t type;
    collision_shape_t shape;
    int wall;
    int offset_x;
    int offset_y;
} c_collision_t;
```