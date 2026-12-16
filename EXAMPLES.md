# macum examples

Worked examples for macum: each one shows a small input with a ansi strip scan problem and the exact report it produces.

## Example 1

```
$ macum sample1.txt
macum: line 1: ok (ansi strip scan)
```

Exit status: 0.

## Example 2

```
$ macum sample2.txt
macum: line 2: fix (ansi strip scan)
```

Exit status: 1.

## Example 3

```
$ macum sample3.txt
macum: line 3: fix (ansi strip scan)
```

Exit status: 1.

