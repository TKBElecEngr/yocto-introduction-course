# Notes

- Toolchain: `aarch64--glibc--stable-2024.05-1`, GCC 13.3.0
- Build command: `make`
- Runtime loader choice: `$ORIGIN RPATH`

## Problems solved

- Which compiler option produces position-independent code, and why is it used for shared-library objects?
  - Answer: `-fPIC`, shared libraries are loaded at runtime and can be placed anywhere
- Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?
  - Answer: Cross compiling builds an executable for a machine with a different architecture than the host PC.
- Which `NEEDED` entry in `hello` records its dependency on your library?
```bash
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
 ```
- Where is `print_message` undefined, and where is it defined?
  - Defined: in `libmessage.so`
  ```bash
     8: 00000000000005d0    12 FUNC    GLOBAL DEFAULT   11 print_message
    69: 00000000000005d0    12 FUNC    GLOBAL DEFAULT   11 print_message
  ```
  - Undefined: in `hello`
  ```bash
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
    82: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
  ```
- Which library supplies the C output routine used by `message.c`?
  - Answer: `libc.so.6`
- How will the **runtime dynamic loader** find `libmessage.so` after the two files are copied to another machine?
  - Answer: `hello` was linked with `-rpath,'$$ORIGIN'`, which stores an `RPATH` of `$ORIGIN` in
    its dynamic section. At runtime, the dynamic loader replaces `$ORIGIN` with the
    directory containing `hello`, and looks there for `libmessage.so`. This works on
    another machine as long as the two files are in the same directory.