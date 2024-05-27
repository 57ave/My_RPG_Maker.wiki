How to set up a pickable component for an entity. First the TOML configuration and the code below (dev friendly).

Key word : `PICKABLE`

## Set if the entity is pickable or not
Key word : `BOOL`

- Not pickable: 0
- Pickable: 1

Add to your toml : `PICKABLE-BOOL = <0/1>`

## Example of a pickable configuration

```toml
PICKABLE-BOOL = 1
```

## The component structure code

``` C
typedef struct pickable_s {
    bool pickable;
} c_pickable_t;
```