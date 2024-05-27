How to set up a temporary component for an entity. First the TOML configuration and the code below (dev friendly).

Key word : `TEMPORARY`

## Set the time
Key word : `TIME`

Time is expressed in seconds.

Add to your toml : `TEMPORARY-TIME = <Integer>`

## Example of a temporary configuration

```toml
TEMPORARY-TIME = 10
```

## The component structure code

``` C
typedef struct temporary_s {
    sfClock *clock;
    size_t time;
} c_temporary_t;
```