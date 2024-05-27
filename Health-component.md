First we'll explain configuration command and then the structure code ( Dev friendly part )

Key word : HEALTH

## Set a Health (required)
&nbsp;&nbsp;&nbsp;&nbsp;Key word : `LIFE`

&nbsp;&nbsp;&nbsp;&nbsp;Add to your toml : `HEALTH-LIFE = <max life>`

## Set a Armor
&nbsp;&nbsp;&nbsp;&nbsp;Key word : `ARMOR`

&nbsp;&nbsp;&nbsp;&nbsp;Add to your toml : `HEALTH-ARMOR = <max armor>`

## The structure code

```C
typedef struct health_s {
    int current_health;
    int max_health;
    int current_armor;
    int max_armor;
} c_health_t;

```