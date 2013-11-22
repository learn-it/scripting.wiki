### Snippets
##### Get command-line options with `getopt`:
```bash
optstring_long="foo,bar:,verbose,help"
optstring_short="fbvh"

opts=$(getopt -o "${optstring_short}" --long "${optstring_long}" --name "$0" -- "$@")
[ $? != 0 ] && exit 1
eval set -- "$opts"

unset foo
unset bar
unset verbose_on
unset verbose_off

while true
do
    case "$1" in
        -f|--foo)
            foo=true
            shift;;
        -b|--bar)
            bar=true
            shift 2;;
        -v|--verbose)
            verbose_on="set -x"
            verbose_off="set +x"
            shift;;
        -h|--help)
            cat <<EOF
This is help!
EOF
            exit
        --) shift; break;;
    esac
done
```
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

##### Push back into indexed array:
```
push_back()
{
    arr=$1; shift
    for val in "$@"
    do
        eval $arr[\${#$arr[@]}]=\$val
    done
}

# Usage:
# push_back array_name value1 [value2] ...
```

### Hints
* Using `local` when declaring/assigning vars inside functions will make them _local_
* `<<<` for expressions works like `<<` for files
* Always remember that when you create pipeline, you create sub-process:
```
$ what=no && echo yes| read what && echo $what
no
```
Don't believe that `read` works?
```
$ what=no && echo yes| (read what && echo $what)
yes
```
* To avoid every-time protection of variables with double quotes (when you need vars as single arguments), turn off **word splitting** by setting `IFS` to empty string:
```
$ IFS=""
$ f() { echo $1; }; x="a b c"; f $x
a b c
```
To return to default behavior unset `IFS`:
```
$ unset IFS
$ f() { echo $1; }; x="a b c"; f $x
a
```
You shouldn't worry about pitfalls unless you `export` IFS to sub-processes. As much as I can find, word splitting is used only in `*` expansion and for `read` (which will be performed in sub-process if you pipe something to it). Be aware that IFS used in different situations, f.ex.:
  - '*' expansion