First we'll explain configuration command and then the structure code ( Dev friendly part )

# What is a mode

&nbsp;&nbsp;&nbsp;&nbsp;A mode is to create scene on your game you’ll have a mode for the launcher with buttons and one where you play with the player and enemies ( Tips : to put every entities on same mode you have to put the same number )

Key word : GAME_MODE

## Set a Mode (required)
&nbsp;&nbsp;&nbsp;&nbsp;Key word : `MODE`

&nbsp;&nbsp;&nbsp;&nbsp;Add to your toml : `GAME_MODE-MODE = <mode>`

## The structure code

```C
typedef struct game_mode_s {
    int mode;
} c_game_mode_t;

```