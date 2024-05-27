How to set up a text component for an entity. First the TOML configuration and the code below (dev friendly).

Key word : `TEXT`

## Set the content
Key word : `CONTENT`

Add to your toml : `TEXT-CONTENT = <"Content">`

## Set the font
Key word : `FONT`

The path to the font file.

Add to your toml : `TEXT-FONT = <"Font">`

## Set the size
Key word : `SIZE`

Add to your toml : `TEXT-SIZE = <Integer>`

## Example of a text configuration

```toml
TEXT-SIZE = 20
TEXT-CONTENT = "HELP ME PLEASE!"
TEXT-FONT = "./assets/font/Milker.otf"
```

## The component structure code

``` C
typedef struct text_s {
    char *content;
    sfText *text;
    sfFont *font;
    int size;
} c_text_t;
```