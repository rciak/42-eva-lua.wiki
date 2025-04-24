# Important preliminary remark

The subsequent relies on what I believe is true - but there is no guarantee that I did not misunderstood something. If you feel that there is something not correct below, please feel free to contact me (42 login name: `reciak`). Any corrections are appreciated.

# Relevant stuff in Questions and answers (or keywords)

The enumeration is just for easier reference when communicating with other human beings.

1. *Why should `libft.h` be included in all `*.c` files although the compiler should work even without doing so?*  
   It is **less error prone**:
    * When `file.c` gets compiled to `file.o` the compiler will notice a **type mismatch** between prototype and function definition.
      --> A danger less that the linker will create a *wrongly assembled program* producing undefined behavior.

2. *Why do functions like*

    ```C
    int isalnum(int c);
    int isalpha(int c);
    ```

    *expect an integer and not an unsigned char?*

    When taking the following into account
    ```
    cat /usr/include/stdio.h | grep -B 2 -A 4 "#define.*EOF"
    ```
    the answer is contained in the man page for `isalpha`:

    ```text
    These  functions  check  whether c, which must have the value of an unsigned char or EOF,
    ```
