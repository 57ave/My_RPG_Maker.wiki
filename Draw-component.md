First we'll explain configuration command and then the structure code ( Dev friendly part )

Key word : DRAW

## Set a Texture (required)
&nbsp;&nbsp;&nbsp;&nbsp;Key word : `TEXTURE`

&nbsp;&nbsp;&nbsp;&nbsp;Add to your toml : `DRAW-TEXTURE = <"path/to/texture">`

## Set a Size (required)
&nbsp;&nbsp;&nbsp;&nbsp;Key word : `SIZE_<axe>`

&nbsp;&nbsp;&nbsp;&nbsp;Add to your toml : 
```
DRAW-SIZE_X = <texture width>
DRAW-SIZE_Y = <texture height>
```

## The structure code

```C
typedef struct draw_s {
    sfSprite *sprite;
    sfTexture *texture;
    sfVector2f size;
} c_draw_t;
```