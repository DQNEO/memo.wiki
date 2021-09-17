# GDB tips


## Commands

* x (examine memory)
* info threads (show threads)

### x (Examine memory)

```
x/1xg 0x7fffffffe5e0
x/1xg -96 + $rbp
x/s
```

## look into stack

expr `-96 + $rbp`