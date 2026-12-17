# ferad examples

Worked examples for ferad: each one shows a small input with a unicode audit problem and the exact report it produces.

## Example 1

```
$ ferad sample1.txt
ferad: setting 1: warn (unicode audit)
```

Exit status: 1.

## Example 2

```
$ ferad sample2.txt
ferad: setting 2: warn (unicode audit)
```

Exit status: 1.

## Example 3

```
$ ferad sample3.txt
ferad: setting 3: fix (unicode audit)
```

Exit status: 1.

