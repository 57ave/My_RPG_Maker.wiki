How to set up a click action for an entity. First the TOML configuration and the code below (dev friendly).

Key word : `CLICKABLE`

## Set the state
Key word : `STATE`

Enumeration:
- IDLE : 0
- HOVERED : 1
- CLICKED : 2

Add to your toml : `CLICKABLE-STATE = <0/1/2>`

## Set the action
- Key word : `CALLBACK`

Add to your toml : `CLICKABLE-CALLBACK = <"ACTION">`

## Example of a click action configuration

```toml
CLICKABLE-STATE = 0
CLICKABLE-CALLBACK = "SHOW-MENU"
```

## List of possible actions to associate
* SHOW-MENU
* PLACE-HOLDER

## The component structure code

``` C
#define CLICK_CALLBACKS_COUNT 1

typedef enum clickable_state_e {
    IDLE = 0,
    HOVERED = 1,
    CLICKED = 2
} c_clickable_state_t;

typedef struct clickable_component_s {
    c_clickable_state_t state;
    void (*on_click)();
} c_clickable_t;

typedef struct on_click_s {
    char *name;
    void (*callback)();
} on_click_t;

static const on_click_t CLICK_CALLBACKS[CLICK_CALLBACKS_COUNT] = {
    {"MENU-BUTTON", &free}
};
```