The `kuli` global variable has some methods that allow to read and append data from/to a database.

Apart from [`kuli.new`](./new), all methods return the interface passed as argument. Because `kuli_t` implements the append method (if created with [`kuli.new`](./new)), you can nicely chain to it append calls:
```
kuli
.append(k, &a)
.append(k, &b)
.append(k, &c);
```
> _full implementation in `tests/write.c`_

