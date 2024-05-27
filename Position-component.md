First we'll explain configuration command and then the structure code ( Dev friendly part )

Key word : POSITION

## Set the x position
&nbsp;&nbsp;&nbsp;&nbsp;Key word : `X`

&nbsp;&nbsp;&nbsp;&nbsp;Add to your toml : `POSITION-X = <x position>`

## Set the y position
&nbsp;&nbsp;&nbsp;&nbsp;Key word : `Y`

&nbsp;&nbsp;&nbsp;&nbsp;Add to your toml : `POSITION-Y = <y position>`

## The structure code

``` C
typedef struct position_s {
    sfVector2f pos;
    sfVector2f new_pos;
} c_position_t;

```