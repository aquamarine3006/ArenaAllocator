# ArenaAllocator

A minimal arena allocator written in C.

## Build

Include `alloc.h` and compile `alloc.c` and `align.c` with your project.

## API

```c
arena_t *arena_create(const size_t capacity);
void    *arena_alloc(const size_t size);
void    *arena_alloc_zero(const size_t size);
void     arena_reset(void);
void     arena_rollback(const size_t size);
size_t   arena_get_cursor(void);
size_t   arena_used(void);
size_t   arena_available(void);
```

## Layout

- `align.c`, `align.h`: memory alignment utilities
- `alloc.c`, `alloc.h`: arena allocator implementation
- `config_alloc.h`: allocator configuration
