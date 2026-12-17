# wijas-ipv6-lint examples

Worked examples for wijas-ipv6-lint: each one shows a small input with a ipv6 lint problem and the exact report it produces.

## Example 1

```
$ wijas-ipv6-lint sample1.txt
wijas-ipv6-lint: URL 1: ok (ipv6 lint)
```

Exit status: 0.

## Example 2

```
$ wijas-ipv6-lint sample2.txt
wijas-ipv6-lint: URL 2: fix (ipv6 lint)
```

Exit status: 1.

## Example 3

```
$ wijas-ipv6-lint sample3.txt
wijas-ipv6-lint: URL 3: ok (ipv6 lint)
```

Exit status: 0.

