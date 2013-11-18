##### Convert optstring_short into case (useful for writing wrappers):
```basic
$ sed -r -e 's/(.)/-\1|/g;s/^(.*)\|$/+(\1)/' <<< abcde
+(-a|-b|-c|-d|-e)
```
Use in combination with `shopt -s extglob`.