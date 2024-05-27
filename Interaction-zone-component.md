How to set up an interaction zone for an entity. First the TOML configuration and the code below (dev friendly).

Key word : `INTERACTION_ZONE`

## Set the radius
Key word : `RADIUS`

Add to your toml : `INTERACTION_ZONE-RADIUS = <Integer>`

## Example of an interaction zone configuration

```toml
INTERACTION_ZONE-RADIUS = 100
```

## The component structure code

``` C
typedef struct interaction_zone_s {
    int radius;
    sfVector2f target_position;
    int step_counter;
    int count;
} c_interaction_zone_t;
```