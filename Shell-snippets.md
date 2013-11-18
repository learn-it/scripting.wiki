### Snippets
##### Convert `$optstring_short` into `case` condition (useful for writing wrappers):
```basic
$ sed -r -e 's/(.)/-\1|/g;s/^(.*)\|$/+(\1)/' <<< abcde
+(-a|-b|-c|-d|-e)
```
Use in combination with `shopt -s extglob`.

##### Check that PATH contains specific directory `$dir`:
```basic
[[ ":$PATH:" == *":${dir}:"* ]] &&
    echo 'Yes!'
```

##### Remove directory `$dir` from PATH:
```
tmp=":${PATH}:"
tmp=${tmp/:${dir}:/:}
tmp=${tmp%:};
PATH=${tmp#:}
```

### Hints
* Using `local` when declaring/assigning vars inside functions will make them _local_