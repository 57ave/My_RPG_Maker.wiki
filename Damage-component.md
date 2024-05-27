How to set up a damage for an entity. First the TOML configuration and the code below (dev friendly).

Key word : `DAMAGE`

## Set the damage
Key word : `DAMAGE`

Add to your toml : `DAMAGE-DAMAGE = <Integer>`

## Example of a damage configuration

```toml
DAMAGE-DAMAGE = 45
```

## The component structure code

``` C
typedef struct damage_s {
    int damage;
} c_damage_t;
```