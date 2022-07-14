A global struct called `kuli` has some methods that allow to read and append data from/to a database.

Each method returns the `kuli` global struct: this allows the code to be more tidy, eg:
```
kuli
.append(k, &a)
.append(k, &b)
.append(k, &c);
```
> _full implementation in `tests/write.c`_