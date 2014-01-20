##### 3-line cycle
```sed
    1 N
    $ { p; q }
    N

    # ... your conditions ...

    P: D

    :end_cycle
        n; h; H; g; N; D

    # ... your loops ...
```

