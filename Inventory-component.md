How to set up the an inventory for an entity. First the TOML configuration and the code below (dev friendly).

Key word : `INVENTORY`

## Set the size
Key word : `SIZE`

Add to your toml : `INVENTORY-SIZE= <Integer>`

## Example of a inventory configuration

```toml
INVENTORY-SIZE = 10
```

## The component structure code

``` C
typedef struct inventory_s {
    int *object_tab;
    size_t size;
} c_inventory_t;
```