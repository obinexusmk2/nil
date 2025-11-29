```c
#ifndef NIL_STATE_H
#define NIL_STATE_H
typedef struct {
    uint8_t  consent;   // 1 = user silence, 0 = system quiet
    uint64_t duration;  // seconds
    uint8_t  memory;    // always 0 (ε)
} nil_state_t;
void enter_nil(nil_state_t *s);
void exit_nil(void);
#endif
```
