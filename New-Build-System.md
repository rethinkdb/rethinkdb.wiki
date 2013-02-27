# TODO

## Rewrite

The current Makefile used to build rethinkdb is very long, complicated and includes a lot of extra functionality than just building the rethinkdb executable. The goal of this rewrite is to make it easier to use, understand and modify.

The new build system is in the branch atnnn/newmake

## Split

The Makefile is now split into different sections, each section in its own file. These files are organized as follows:

* `Makefile` -- The top-level Makefile. It delegates to mk/main.mk 
* `configure` -- A shell script.
* `src/build.mk` -- Rules for building the rethinkdb executable.
* `src/Makefile` -- Sets TOP = .. and includes the top-level Makefile
* `mk/main.mk` -- This Makefile simply includes all the other Makefiles.
* `mk/support.mk` -- Download and build the toolchain (node, v8, ...).
* `mk/install.mk` -- make install
* `mk/packaging.mk` -- make deb, make osx
* `mk/webui.mk` -- make web-assets
* ...

## 

```
$ make
    [1/110] CC src/arch/io/disk.cc -o build/debug/obj/arch/io/disk.o
    [2/110] CC src/buffer_cache/mirrored/patch_memory_storage.cc -o build/debug/obj/buffer_cache/mirrored/patch_memory_storage.o
```