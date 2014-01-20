##### 3-line cycle
```sed
    1 N
    $ { p; q }
    N

    # ... your conditions ...

    P; D

    :end_cycle
        n; h; H; g; N; D

    # ... your loops ...
```

##### Delete multiple empty lines and empty lines before '}' (C/C++)
```sed
    N
    $ { p; q }
    /^\s*\n\s*}/ D
    /^\s*\n\s*$/ D
    P; D
```
