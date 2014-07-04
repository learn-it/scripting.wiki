##### Track memory usage
```
ps axv --sort -rss
```

##### Select process by command name
```
ps -C <command_name>
```

##### Check PGID of processes
```
ps axfj
```

##### Turn off headers
```
ps h
```
more portable:
```
ps --no-headers
```