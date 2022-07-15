### Description

A type used internally for the [`kuli`](./Global-variable:-kuli) global variable. All "methods" are initialized in the `src/kuli.c` file.
All its properties are function pointers, in order to simulate the "methods" effect of OOP.

### Properties

* [`struct kuli_s (*new)    (FILE *map, FILE* data)`](./Method:-new)
* [`struct kuli_s (*first)  (struct kuli_s k)`](./Method:-first)
* [`struct kuli_s (*next)   (struct kuli_s k)`](./Method:-next)
* [`struct kuli_s (*prev)   (struct kuli_s k)`](./Method:-prev)
* [`struct kuli_s (*this)   (struct kuli_s k, kuli_entry_t *dst, uint32_t n)`](./Method:-this)
* [`struct kuli_s (*append) (struct kuli_s k, kuli_entry_t *src)`](./Method:-append)