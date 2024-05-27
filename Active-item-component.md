How to set up an active item component for an entity. First the TOML configuration and the code below (dev friendly).

Key word : `ACTIVE_ITEM`

## Set the file
Key word : `FILE`

The path to the entity file to be created.

Add to your toml : `ACTIVE_ITEM-FILE = <"PATH">`

## Example of an active item action configuration

```toml
ACTIVE_ITEM-FILE = ""
```

## The component structure code

``` C
typedef struct active_item_s {
    char **file;
} c_active_item_t;
```