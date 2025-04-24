# Important preliminary remark

The subsequent relies on what I believe is true - but there is no guarantee that I did not misunderstood something. If you feel that there is something not correct below, please feel free to contact me (42 login name: `reciak`). Any corrections are appreciated.

# Relevant stuff in Questions and answers (or keywords)

* *Why should `libft.h` be included in all `*.c` files although the compiler should work even without doing so?*  
  It is **less error prone**:
    * When `file.c` gets compiled to `file.o` the compiler will notice a **type mismatch** between prototype and function definition  
      --> A danger less that the linker will created a *wrongly assembled program* producing undefined behavior.