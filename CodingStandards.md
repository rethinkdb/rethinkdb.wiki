This document describes *some* coding practices.  Some others are covered by the first basic rule, and they haven't been broken yet, so nobody's bothered putting them here.

# The Basics

* Write your code the same way other code is written.
* Avoid the use of bad boost libraries.  Non-bad boost libraries are fine.

# Explicit Suggestions

* Do not use C-style casts.  Use `static_cast` for casting integers, casting to and from void pointers, and casting between super- and subclasses.  Use `reinterpret_cast` for unsafe pointer reinterpretation casts.

  > C-style casts can discard `const` information.

  > `reinterpret_cast` does *not* behave correctly when casting between superclass and subclass.

* Put spaces after `if`, `while`, `for`, etc.  It's "`if (...)`", not "`if(...)`".

* Put whitespace around infix operators and after commas.

  > Use `good_t<T, U>`, not `bad_t<T,U>`.  Make sure to use `DEBUG_ONLY(arg, )`, not `DEBUG_ONLY(arg,)`, if only to satisfy `scripts/check_style.sh`.

* Use full paths in `#include` lines, e.g. `#include "btree/node.hpp", not `#include "node.hpp"`.

  > This is more readable, decreases the chance of accidentally including the wrong file, and `scripts/process_headers.pl` relies on full paths.

* Includes should be in a standard order: the corresponding header file (if this is a cc file), system C headers, system C++ headers, the boost headers, and local include files, ideally in alphabetic order, with space between sections.  If there are boost headers, the boost headers must have the local header file `"errors.hpp"` included before them, to make boost assertions go through our error system.

  An example, from the imaginary file `foo/bar.cc`:

  ```
#include "foo/bar.hpp"

#include <math.h>
#include <stdarg.h>

#include <map>

#include "errors.hpp"
#include <boost/bind.hpp>
#include <boost/function.hpp>

#include "arch/arch.hpp"
#include "concurrency/pmap.hpp"
#include "utils.hpp"
  ```

* Do not indent the body of namespaces.

* The end of a large namespace body should be marked with a comment:

  ```
namespace foo {
// ...
// 100 lines of code here
// ...
} /* namespace foo */

namespace bar {
// ...
// 100 lines of code here
// ...
}  // namespace bar
  ```

* Output parameters should go at the end of argument lists and have "out" in their name.

  Example:

  ```
bool make_foo(uint32_t quux, uint32_t baz, foo_t *foo_out);
  ```

  > This refers to functions that *overwrite* the output parameter, not `memcpy`-like functions that copy to an array, or other functions that modify an existing value (possibly by appending data, which could be regarded as a form of output, but that's not what an output parameter is).