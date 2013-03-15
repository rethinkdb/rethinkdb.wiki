## Migrating data from previous versions of RethinkDB
Due to improvements in the data format, you will need to migrate your existing RethinkDB data files before upgrading to RethinkDB 1.4.

You can use the handy [data migration script](https://github.com/rethinkdb/rethinkdb/tree/ql-refactor/scripts/migration) to easily migrate your cluster to the new version.

## Driver changes
* RethinkDB's data model is no longer explicitly tied to JSON (though it continues to support all JSON types).
* There is no longer an `r` shortcut object in the Python module. The preferred way to load the driver is now `import rethinkdb as r`.
* Constructing a connection no longer sets a global implicit connection variable. It must be explicitly passed to `run`.
* Connections no longer support `run`. You must call `run` on the query, passing the connection.
* The Python `BatchedIterator` object is now called `Cursor` and only supports basic Python iteration.
* The JavaScript driver has adopted the node callback convention whereby any error is passed as the first argument followed by the successful result.
* Streaming results in the JavaScript driver are now accessed through a cursor object passed to the query's callback. This cursor object supports three methods of iteration.
    - Recursive `hasNext` (synchronous), `next` (asynchronous) calls
    - A single `each` (asynchronous) call
    - Conversion to a native array through `toArray` (asynchronous)

## ReQL changes

* The `do` (funcall) command has been added.
* `let` and `let_var` have been dropped in favor of binding vars through `do`.
* Many commands that once operated either on streams or objects have now been combined single polymorphic functions.
   - `pluck`
   - `without`
   - `merge`
   - `update`
   - `replace`
   - `delete`
* This has `pick` and `unpick` to be dropped.
* The `base` term of both `reduce` and `grouped_map_reduce` has been made optional
* All operations that once took an attribute name to use for a primary key lookup now do not
   - `eq_join`
   - `get`
   - `between`
* The `type_of` command has been added allowing access to runtime type information (returned as a string).
* The `coerce_to` command has been added supporting the same type names as `type_of`.
* The behavior of `js` has changed significantly. Strings passed to the `js` command are now treated exactly as if you had passed them to `eval` in V8. The implicit variable (`row`) can no longer be accessed through `this` nor is the current ReQL let scope automatically loaded into the JavaScript execution environment. To pass variables to JavaScript, construct a JavaScript function expression and invoke it with the desired object. This JS function object can then be anywhere a ReQL function is accepted (e.g. `map`, `filter`, `do`).

## Change log description

RethinkDB and the RQL language are still in their adolescence but are growing up quickly! We've heard lots of feeback from our courageous early adopters and have made lots of improvements to the query language. In order to ensure a consistent, clean, and efficient API this has meant in places breaking backwards compatibility with 1.3. Many queries will continue to work without modification and for those that do we hope you'll appreciate the simpler and more elegant code that should be the result.

The biggest changes to the query language involve variable bindings. No one was ever very happy with the ugly and error prone `let` / `let_var` system. Fortunately we had an elegant solution sitting right under our noses the whole time: leveraging our existing pattern of lambda function argument binding. The new `do` operation, which can be though of as map for single values, can be used to replace all those old `let` calls. This is probably best shown in an example:

```javascript
# In 1.3
r.let({'sum': (r.expr(1) + 2)}, r.let_var('sum') * r.let_var('sum')) => 9
# In 1.4
(r.expr(1) + 2).do(lambda sum: sum * sum) => 9
```

This also affects the way that the existing `js` command works. In 1.3 all bound `let` variables were accessible as global variables within your JavaScript snippets. In addition to forcing the use of the ugly `let` command this also required a complex implementation we found to be inefficient and error prone. Once again, the solution was to leverage lambda function syntax. Any JavaScript expression that evaluates to a JavaScript function object can now be used anywhere a ReQL function is accepted, including in the new `do` command.

```javascript
# in 1.3
r.table('users').filter(lambda row: r.let({'user_name': row['name']}, r.js("user_name.search(/^[Mm]/);")))
# in 1.4
r.table('users').filter(r.js("(function(user) { return user.name.search(/^[Mm]/); })")
```

The other big change addresses a source of frustration for many, the old ad-hoc approach to type conversion. There are two new operations `type_of` and `coerce_to` that replace this functionality.

There have been many other nips and tucks through out the query language. A few commands have been dropped in favor of single polymorphic functions to take on their old roles. No longer is it necessary to remember the distinction between `pick` and `pluck`, it's just `pluck` for both single objects and streams of objects. Similarly for `without` and `merge`. Some arguments were made optional (the 'base' term for `reduce`) or removed altogether (unnecessary 'key' arguments where the primary key is necessary anyway).

The driver API's have also been cleaned up and made more developer friendly. Node users, we heard you and now support the standard callback conventions where we can and redesigned the cursor API to more easily support streaming data.

All together, we think that the changes add up to a significant improvement to the language and look forward to your further feedback.