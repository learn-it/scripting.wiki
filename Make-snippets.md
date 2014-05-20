##### Recurse into subdirs
```
SUBDIRS = ...

define make-recursive
	for subdir in $(SUBDIRS); do \
		make -C $$subdir $@; \
	done
endef

your_target:
	...
	$(make-recursive)
	...
```
