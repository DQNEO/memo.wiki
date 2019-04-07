# GDB使い方メモ

## x (Examine)

```
x/xg 0x7fffffffe5e0
x/xg -96 + $rbp
```

## look into stack

expr `-96 + $rbp`