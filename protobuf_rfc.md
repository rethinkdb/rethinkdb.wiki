```c
////////////////////////////////////////////////////////////////////////////////
//                            THE HIGH-LEVEL VIEW                             //
////////////////////////////////////////////////////////////////////////////////

// Process: First send the magic number for the version of the protobuf you're
// targetting (in the [Version] enum).  This should **NOT** be sent as a
// protobuf; just send the little-endian 32-bit integer over the wire raw.
// Next, send [Query] protobufs and wait for [Response] protobufs with the same
// token.  You can see an example exchange below in **EXAMPLE**.

// A query consists of a [Term] to evaluate and a unique-per-connection
// [token].

// Tokens are used for two things:
// * Keeping track of which responses correspond to which queries.
// * Batched queries.  Some queries return lots of results, so we send back
//   batches of <1000, and you need to send a [CONTINUE] query with the same
//   token to get more results from the original query.
////////////////////////////////////////////////////////////////////////////////

// This enum contains the magic numbers for your version.  See **THE HIGH-LEVEL
// VIEW** for what to do with it.
enum Version {
    V0_1 = 0xaf61ba36;
};

// You send a Query with a [Term] to evaluate and a unique-per-connection token.
message Query {
    // A [Term] is how we represent the operations we want a query to perform.
    required Term query = 1;
    required uint64 token = 2;
    option bool noreply = 3 [default = false]; // CURRENTLY IGNORED, NO SERVER SUPPORT
};

// You get back a response with the same [token] as your query.
message Response {
    enum ResponseType {
        // These response types indicate success.
        SUCCESS_ATOM     = 1; // Query returned a single RQL datatype.
        SUCCESS_SEQUENCE = 2; // Query returned a sequence of RQL datatypes.
        SUCCESS_PARTIAL  = 3; // Query returned a partial sequence of RQL
                              // datatypes.  If you send a query with the [Term]
                              // [CONTINUE] and the same token as this
                              // response, you will get more of the sequence.
                              // Keep sending [CONTINUE] until you get back
                              // [SUCCESS_SEQUENCE].

        // These response types indicate failure.
        CLIENT_ERROR  = 16; // Means the client is buggy.  An example is if the
                            // client sends a malformed protobuf, or tries to
                            // send [CONTINUE] for an unknown token.
        TYPE_ERROR    = 17; // Means the query failed during type checking.  An
                            // example is if you try to call [pick] on a table;
                            // [pick] only acts on objects, so that can never be
                            // correct.
        RUNTIME_ERROR = 18; // Means the query failed at runtime.  An example is
                            // if you add together two values from a table, but
                            // they turn out at runtime to be booleans rather
                            // than numbers.
    };
    required ResponseType type = 1;
    required uint64 token = 2;

    // [response] contains 1 RQL datum if [type] is [SUCCESS_ATOM], or many RQL
    // data if [type] is [SUCCESS_SEQUENCE] or [SUCCESS_PARTIAL].  It contains 1
    // error message (of type [R_STR]) in all other cases.
    repeated Datum response = 3;

    // If [type] is [CLIENT_ERROR], [TYPE_ERROR], or [RUNTIME_ERROR], then a
    // backtrace will be provided.  The backtrace says where in the query the
    // error occured.  Ideally this information will be presented to the user as
    // a pretty-printed version of their query with the erroneous section
    // underlined.  A backtrace is a series of 0 or more [Frame]s, each of which
    // specifies either the index of a positional argument or the name of an
    // optional argument.  (Those words will make more sense if you look at the
    // [Term] message below.)
    message Frame { // A frame of the backtrace.
        enum FrameType {
            POS = 1; // Error occured in a positional argument.
            OPT = 2; // Error occured in an optional argument.
        };
        required FrameType type = 1;
        optional uint64 pos = 2; // The index of the positional argument.
        optional string opt = 3; // The name of the optional argument.
    };
    repeated Frame backtrace = 4; // Contains n [Frame]s when you get back an error.
};

// A [Datum] is a chunk of data that can be serialized to disk or returned to
// the user in a Response.  Currently we only support JSON types, but we may
// support other types in the future (e.g., a date type or an integer type).
message Datum {
    enum DatumType {
        R_NULL   = 1;
        R_BOOL   = 2;
        R_NUM    = 3; // a double
        R_STR    = 4;
        R_ARRAY  = 5;
        R_OBJECT = 6;
    };
    required DatumType type      = 1;
    optional bool r_bool        = 2;
    optional double r_num       = 3;
    optional string r_str       = 4;

    repeated Datum r_array       = 5;
    message AssocPair {
        required string key = 1;
        required Datum val   = 2;
    };
    repeated AssocPair r_object = 6;
};

// A [Term] is either a piece of data (see **Datum** above), or an operator and
// its operands.  If you have a [Datum], it's stored in the member [datum].  If
// you have an operator, its positional arguments are stored in [args] and its
// optional arguments are stored in [optargs].
//
// A note about type signatures:
// We use the following notation to denote types:
//   arg1_type, arg2_type, argrest_type... -> result_type
// So, for example, if we have a function `avg` that takes any number of
// arguments and averages them, we might write:
//   NUM... -> NUM
// Or if we had a function that took one number modulo another:
//   NUM, NUM -> NUM
// Or a function that takes a table and a primary key of any RQL datatype, then
// retrieves the entry with that primary key:
//   Table, RQL -> OBJECT
// Also, some Data are marked as [LIT], meaning that they must be provided
// literally.  E.g. `LIT(STR)` means you must provide a literal string datum
// rather than a term that evaluates to a string.
message Term {
    enum TermType {
        // A RQL datum, stored in `datum` below.
        DATUM        = 1;

        // Special: Evaluate the terms in [args] and make an array out of the
        // resulting data.
        MAKE_ARRAY   = 2;
        // Special: Evaluate the terms in [optargs] and make an object out of
        // the resulting data.
        MAKE_OBJ     = 2;

        // * Compound types
        // Takes a variable name and returns a reference to that variable.
        // http://www.rethinkdb.com/api/#js:control_structures-letvar
        VAR          = 10; // LIT(STR) -> Variable
        // Takes some javascript code and executes it.
        // http://www.rethinkdb.com/api/#js:control_structures-js
        JAVASCRIPT   = 12; // STR -> DATUM
        // Takes a string and throws an error with that message.
        // http://www.rethinkdb.com/api/#js:control_structures-error
        ERROR        = 13; // STR -> <throws an error>
        // Takes nothing and returns a reference to the implicit variable.
        // http://www.rethinkdb.com/api/#js:writing_data-update (second example, the `r`)
        IMPLICIT_VAR = 14; // -> Variable

        // * Data Operators
        // Returns a reference to a database.
        // http://www.rethinkdb.com/api/#js:selecting_data-db
        DB         = 15; // STR -> DB
        // Returns a reference to a table.
        // http://www.rethinkdb.com/api/#js:selecting_data-table
        TABLE      = 16; // STR, DB -> Table
                         // Optargs: use_outdated (BOOL)
        // Gets a single element from a table by its primary key.
        // http://www.rethinkdb.com/api/#js:selecting_data-get
        GET_BY_KEY = 17; // Table, STR -> DATUM
                         // Optargs: attribute (LIT(STR))

        // Simple DATUM Ops
        // http://www.rethinkdb.com/api/#js:json_operators-eq
        EQ  = 18; // DATUM... -> BOOL
        // http://www.rethinkdb.com/api/#js:json_operators-ne
        NE  = 19; // DATUM... -> BOOL
        // http://www.rethinkdb.com/api/#js:json_operators-lt
        LT  = 20; // DATUM... -> BOOL
        // http://www.rethinkdb.com/api/#js:json_operators-le
        LE  = 21; // DATUM... -> BOOL
        // http://www.rethinkdb.com/api/#js:json_operators-gt
        GT  = 22; // DATUM... -> BOOL
        // http://www.rethinkdb.com/api/#js:json_operators-ge
        GE  = 23; // DATUM... -> BOOL
        // http://www.rethinkdb.com/api/#js:json_operators-not
        NOT = 24; // BOOL -> BOOL
        // ADD can either add two numbers or concatenate two arrays.
        // http://www.rethinkdb.com/api/#js:json_operators-add
        ADD = 25; // ARRAY... -> ARRAY
                  // NUM... -> NUM
        // http://www.rethinkdb.com/api/#js:json_operators-sub
        SUB = 26; // NUM... -> NUM
        // http://www.rethinkdb.com/api/#js:json_operators-mul
        MUL = 27; // NUM... -> NUM
        // http://www.rethinkdb.com/api/#js:json_operators-div
        DIV = 28; // NUM... -> NUM
        // http://www.rethinkdb.com/api/#js:json_operators-mod
        MOD = 29; // NUM, NUM -> NUM

        // DATUM Array Ops
        // Append a single element to the end of an array (like `snoc`).
        // http://www.rethinkdb.com/api/#js:document_manipulation-append
        APPEND = 30; // ARRAY, DATUM -> ARRAY
        // http://www.rethinkdb.com/api/#js:transformations-slice
        SLICE  = 31; // Sequence -> Sequence
                     // Optargs: left_extent (NUM), right_extent (NUM)

        // DATUM Object Ops
        // Get a particular attribute out of an object.
        // http://www.rethinkdb.com/api/#js:document_manipulation-getattr
        GETATTR  = 32; // OBJECT, STR -> DATUM
        // Check whether an object contains a particular attribute.
        // http://www.rethinkdb.com/api/#js:document_manipulation-contains
        CONTAINS = 33; // OBJECT, STR -> BOOL
        // Get a subset of an object by selecting some attributes to preserve.
        // http://www.rethinkdb.com/api/#js:document_manipulation-pick
        PICK     = 34; // OBJECT, STR... -> OBJECT
        // Get a subset of an object by selecting some attributes to discard.
        // http://www.rethinkdb.com/api/#js:document_manipulation-unpick
        UNPICK   = 35; // OBJECT, STR... -> OBJECT
        // Merge two objects (right-preferential).
        // http://www.rethinkdb.com/api/#js:document_manipulation-merge
        MERGE    = 36; // OBJECT, OBJECT -> OBJECT

        // Sequence Ops
        // Map [PICK] over a sequence.
        // http://www.rethinkdb.com/api/#js:transformations-pluck
        PLUCK              = 37; // Sequence, STR... -> Sequence
        // Map [UNPICK] over a sequence.
        // http://www.rethinkdb.com/api/#js:transformations-without
        WITHOUT            = 38; // Sequence, STR... -> Sequence
        // Get all elements of a sequence between two values.
        // http://www.rethinkdb.com/api/#js:selecting_data-between
        BETWEEN            = 39; // Sequence -> Sequence
                                 // Optargs: left_bound (DATUM), right_bound (DATUM)
        // http://www.rethinkdb.com/api/#js:aggregation-reduce
        REDUCE             = 40; // Sequence, DATUM, FUNC (arity 2) -> DATUM
        // http://www.rethinkdb.com/api/#js:transformations-map
        MAP                = 41; // Sequence, FUNC (arity 1) -> Sequence
        // http://www.rethinkdb.com/api/#js:selecting_data-filter
        FILTER             = 42; // Sequence, FUNC (arity 1) -> Sequence
        // Map a function over a sequence and then concatenate the results together.
        // http://www.rethinkdb.com/api/#js:transformations-concatMap
        CONCATMAP          = 43; // Sequence, FUNC (arity 1) -> Sequence
        // Order a sequence based on one or more attributes.
        // http://www.rethinkdb.com/api/#js:transformations-orderby
        ORDERBY            = 44; // Sequence, ARRAY -> Sequence
        // Get all distinct elements of a sequence (like `uniq`).
        // http://www.rethinkdb.com/api/#js:aggregation-distinct
        DISTINCT           = 45; // Sequence -> Sequence
        // Count the number of elements in a sequence.
        // http://www.rethinkdb.com/api/#js:aggregation-count
        COUNT              = 46; // Sequence -> NUM
        // Take the union of two sequences (preserves duplicate elements!).
        // http://www.rethinkdb.com/api/#js:transformations-union
        UNION              = 47; // Sequence... -> Sequence
        // Get the Nth element of a sequence.
        // http://www.rethinkdb.com/api/#js:transformations-nth
        NTH                = 48; // Sequence, NUM -> DATUM
        // Takes a sequence, and three functions:
        // - A function to group the sequence by.
        // - A function to map over the groups.
        // - A reduction to apply to each of the groups.
        // http://www.rethinkdb.com/api/#js:transformations-nth
        GROUPED_MAP_REDUCE = 49; // Sequence, FUNC (arity 1), FUNC (arity 1),
                                 // FUNC (arity 2) -> OBJECT
        // Groups a sequence by one or more attributes, and then applies a reduction.
        // http://www.rethinkdb.com/api/#js:aggregation-groupby
        GROUPBY            = 54; // Sequence, ARRAY, FUNC (arity 2) -> OBJECT
        // http://www.rethinkdb.com/api/#js:joins-inner
        INNER_JOIN         = 50; // Sequence, Sequence, FUNC (arity 2) -> Sequence
        // http://www.rethinkdb.com/api/#js:joins-outer
        OUTER_JOIN         = 51; // Sequence, Sequence, FUNC (arity 2) -> Sequence
        // An inner-join that does an equality comparison on two attributes.
        // http://www.rethinkdb.com/api/#js:joins-eqJoin
        EQ_JOIN            = 52; // Sequence, Sequence -> Sequence
                                 // Optargs: left_attr (LIT(STR)), right_attr (LIT(STR))

        // * Conversion Ops
        // Converts any sequence to an array.  This forces the whole thing into memory.
        // http://www.rethinkdb.com/api/#js:sequence_conversion-streamtoarray
        TO_ARRAY = 53; // Sequence -> ARRAY

        // * Write Ops (the OBJECTs contain data about number of errors etc.)
        // Updates all the rows in a selection.  Calls its FUNC with the row
        // to be updated, and then merges the result of that call.
        // http://www.rethinkdb.com/api/#js:writing_data-update
        UPDATE   = 55; // Selection, FUNC (arity 1) -> OBJECT
        // Deletes all the rows in a selection.
        // http://www.rethinkdb.com/api/#js:writing_data-delete
        DELETE   = 56; // Selection -> OBJECT
        // Replaces all the rows in a selection.  Calls its FUNC with the row
        // to be replaced, and then discards it and stores the result of that
        // call.
        // http://www.rethinkdb.com/api/#js:writing_data-replace
        REPLACE  = 57; // Selection, FUNC (arity 1) -> OBJECT
        // Inserts into a table.  If `upsert` is true, overwrites entries with
        // the same primary key (otherwise errors).
        // http://www.rethinkdb.com/api/#js:writing_data-insert
        INSERT   = 58; // Table, Sequence -> OBJECT
                       // Optargs: upsert (BOOL)

        // * Administrative OPs
        // Creates a database with a particular name.
        // http://www.rethinkdb.com/api/#js:manipulating_databases-db_create
        DB_CREATE    = 60; // STR -> OBJECT
        // Drops a database with a particular name.
        // http://www.rethinkdb.com/api/#js:manipulating_databases-db_drop
        DB_DROP      = 61; // STR -> OBJECT
        // Lists all the databases by name.  (Takes no arguments)
        // http://www.rethinkdb.com/api/#js:manipulating_databases-db_list
        DB_LIST      = 62; // -> ARRAY
        // Creates a table with a particular name in a particular database.
        // http://www.rethinkdb.com/api/#js:manipulating_tables-table_create
        TABLE_CREATE = 63; // DB, STR -> OBJECT
                           // Optargs: datacenter (STR), primary_key (STR),
                           //          cache_size (NUM)
        // Drops a table with a particular name from a particular database.
        // http://www.rethinkdb.com/api/#js:manipulating_tables-table_drop
        TABLE_DROP   = 64; // DB, STR -> OBJECT
        // Lists all the tables in a particular database.
        // http://www.rethinkdb.com/api/#js:manipulating_tables-table_list
        TABLE_LIST   = 65; // DB -> ARRAY

        // * Control Operators
        // Binds some variables to [Term]s and executes its body with them in scope.
        // For example, the OBJECT might be `{:x => 1}`.
        // http://www.rethinkdb.com/api/#js:control_structures-let
        LET    = 66; // OBJECT, Term -> Term
                     // ^^^^^^ Variable bindings
        // Executes its first argument, and returns its second argument if it
        // got [true] or its third argument if it got [false] (like an `if`
        // statement).
        // http://www.rethinkdb.com/api/#js:control_structures-branch
        BRANCH = 67; // BOOL, Term, Term -> Term
        // Returns true if any of its arguments returns true (short-circuits).
        // (Like `or` in most languages.)
        // http://www.rethinkdb.com/api/#js:json_operators-or
        ANY    = 68; // BOOL... -> BOOL (short-circuits like [or])
        // Returns true if all of its arguments return true (short-circuits).
        // (Like `and` in most languages.)
        // http://www.rethinkdb.com/api/#js:json_operators-and
        ALL    = 69; // BOOL... -> BOOL (short-circuits like [and])
        // Iterates over all the entries in a sequence, and executes 1 or more
        // write ops.  Calls its FUNC with each entry in the sequence and
        // executes the array of terms that FUNC returns.
        // http://www.rethinkdb.com/api/#js:control_structures-foreach
        FOREACH  = 59; // Sequence, FUNC (arity 1) -> OBJECT
                       //           ^^^^^^ should return an array of write terms

////////////////////////////////////////////////////////////////////////////////
////////// Special Terms
////////////////////////////////////////////////////////////////////////////////

        // An anonymous function.  Takes an array of strings representing
        // variable names, and a [Term] to execute with those in scope.  Returns
        // a function that may be passed an array of arguments, then executes
        // the Term with those bound to the variable names.
        // The user will never construct this directly.  We use it internally
        // for things like `map` which take a function.  The "arity" of a [FUNC]
        // is the number of arguments it takes.
        // For example, here's what `_X_.map{|x| x+1}` turns into:
        // Term {
        //   type = MAP;
        //   args = [_X_,
        //           Term {
        //             type = FUNC;
        //             args = [Term {
        //                       type = DATUM;
        //                       datum = Datum {
        //                         type = R_ARRAY;
        //                         r_array = [Datum { type = R_STR; r_str = "x_001"; }];
        //                       };
        //                     },
        //                     Term {
        //                       type = ADD;
        //                       args = [Term {
        //                                 type = VAR;
        //                                 args = [Term {
        //                                           type = DATUM;
        //                                           datum = Datum { type = R_STR; r_str = "x_001"};
        //                                         }];
        //                               },
        //                               Term {
        //                                 type = DATUM;
        //                                 datum = Datum { type = R_NUM; r_num = 1; };
        //                               }];
        //                     }];
        //           }];
        FUNC = 70; // ARRAY(LIT(STR)), Term -> ARRAY -> Term

        // * Query Ops
        // [CONTINUE] is sent after getting back [SUCCESS_PARTIAL] to get more
        // of the stream.
        CONTINUE = 71; // Send with the token of the query to continue.
        // [STOP] may be sent to stop a query that is partway through executing.
        // Usually sent after [SUCCESS_PARTIAL] if you decide you don't want
        // more data.
        STOP     = 72; // Send with the token of the query to stop.
    };
    required TermType type = 1;

    // This is only used when type is DATUM.
    optional Datum datum;

    repeated Term args = 7; // Holds the positional arguments of the query.
    message AssocPair {
        required string key = 1;
        required Term val   = 2;
    };
    repeated AssocPair optargs = 8; // Holds the optional arguments of the query.
    // (Note that the order of the optional arguments doesn't matter; think of a Hash.)
};

////////////////////////////////////////////////////////////////////////////////
//                                  EXAMPLE                                   //
////////////////////////////////////////////////////////////////////////////////
//   ```ruby
//   r.table('tbl', {:use_outdated => true}).insert([{:id => 0}, {:id => 1}])
//   ```
// Would turn into:
//   Term {
//     type = INSERT;
//     args = [Term {
//               type = TABLE;
//               args = [Term {
//                         type = R_DATUM;
//                         r_datum = Datum { type = R_STR; r_str = "tbl"; };
//                       }];
//               optargs = [["use_outdated",
//                           Term {
//                             type = R_DATUM;
//                             r_datum = Datum { type = R_BOOL; r_bool = true; };
//                           }]];
//             },
//             Term {
//               type = R_ARRAY;
//               args = [Term {
//                         type = R_DATUM;
//                         r_datum = Datum { type = R_OBJECT; r_object = [["id", 0]]; };
//                       },
//                       Term {
//                         type = R_DATUM;
//                         r_datum = Datum { type = R_OBJECT; r_object = [["id", 1]]; };
//                       }];
//             }]
//   }
// And the server would reply:
//   Response {
//     type = SUCCESS_ATOM;
//     token = 1;
//     response = [Datum { type = R_OBJECT; r_object = [["inserted", 2]]; }];
//   }
// Or, if there were an error:
//   Response {
//     type = RUNTIME_ERROR;
//     token = 1;
//     response = [Datum { type = R_STR; r_str = "The table `tbl` doesn't exist!"; }];
//     backtrace = [Frame { type = POS; pos = 0; }, Frame { type = POS; pos = 0; }];
//   }
```

## Bill's Feedback
* ~~The order token should be an sint64. Just in64 will use zig zag encoding and thus be less efficient when order tokens are only positive numbers (which they will be for smart implementations)~~
* I would also say that protubfs provides efficient serialialization across many languages, a wheel that we would have to reinvent if we used our own serialization format. It also prevents a whole class of errors that driver implementers would otherwise have to worry about by providing them with a compiler enforced spec for the wire protocol.
* I would also say (in "about our thought process") that we saw right now as the last best opportunity to introduce a big change like this. That we are committed as part of company culture to avoiding technical debt. That we couldn't let something like this stand despite the headache of changing the core of our protocol after public release.
* ~~We should introduce the type hierarchy and type annotation system used in the spec at the top in a big comment. What these types mean is probably going to be the biggest source of confusion when people first see this.~~
* ~~This is also probably the best chance we're going to get to change the behavior of meta queries. Having them return nothing is still confusing. We can then get rid of the success empty type. You should get JSON clearly explaining what happened on both success and failure. If the programmer wants to ignore what that JSON says then that's her prerogative.~~
* ~~I kind of like how R_ARRAY is kind of like a function that bundles it's arguments into an array. Similarly with all the primitives. Thus everything is united in the simple framework of OP [args...] including construction of basic types. :)~~
* We should be explicit about extensibility in the spec. We should explicitly reserve ids for third party extensions with an "extensions" declaration. We should also explicitly reserve ids for future internal extensions (such as a primitive integer or date datatype).

And that's all I got for now. Cleaning up technical debt is fun!

## Joe's Feedback

* ~~I made a comment above but I'll make it here too so it's tied to me:
TODO(maybe): you're free to dismiss this as feature creeping but this 
might be a nice time to add a noreply flag on the Query message that
way it would be possible to easily implement connection pools which
greatly increase performance. We wouldn't have to actually respect 
that flag yet it just might be nice to get it in the API now while we're 
changing it.~~

* ~~I think given that we're making this ready for public consumption now is
probably the time to add some versioning information to the spec. To avoid
cryptic error messages in clients.~~

* ~~I'm a little bit confused about which fields are present in a lambda.
Could we have some examples?~~ Why do we need the restriction that lambdas 
only work inside map etc. wouldn't it be possible to have them work anywhere
and maybe even allow us to get rid of let and have only lambda?
People still can't make infinite loops I believe because they can't bind
lambdas to variables.

**mlucy**: We also wouldn't be able to pass lambdas to other lambdas, because that effectively stores them in a variable.  We *also* wouldn't be able to store lambdas in compound data structures like arrays, because we can store those in variables or pass them to other lambdas.  I talked to Slava, though, and we thought maybe a funcall primitive would be useful for some queries; if we add that we'd probably relax the restriction on where lambdas can be.

**jd**: I think adding a funcall primitive makes a lot of sense. Basically it would be equivalent to a "let" in which the bindings are the arguments of the lambda and the bodies are the same. We need to have this restriction on binding lambdas in "lets" anyways but if we add a funcall primitive then we can completely get rid of "let" which is +1 to simplicity. Furthermore I think "let" is just downright confusing in a lot of cases for example it wasn't immediately obvious to slava that "let" was the "best" way to call js on a single piece of data. Further furthermore if clients still want to keep let around they could implement it in terms of a funcall.

**mlucy**: Implementing let in terms of funcall brings up the old backtraces problem.  I think let as it is now is terrible, so I wouldn't be opposed to dropping it and just having funcall.  In my head, it would look like this:
```ruby
r.table('ppl').get('Joe').call {|joe|
  joe[:attr1] + joe[:attr2]
}.run
```
This gets rid of the old variable names problem (we could drop letvar with its special behavior) and looks natural (at least to me).

* Another question: we had a number of times we wanted to do something as driver side sugar, in some cases we actually did. This is really nice because it's easy but it messes up backtraces is there anything we can do now to alleviate that problem?

**mlucy**: Usually this sort of sugar turns a simple expression into a more complicated one.  Now that the backtraces are sane, it wouldn't be too hard to just stop descending the tree early when we hit a "sugared" expresion in it, and underline the whole sugared expression.  Which is non-optimal but better than nothing.  (In general, though, I think we should avoid this: it might be 10 times as much work to implement something on the server, but if we have 20 clients it's worthwhile.)

## Tim's feedback

* Previously we were very strict about where write queries could appear: at the top level or in a foreach, but nowhere else. Metaqueries could only appear at the top level. This new spec seems to relax those restrictions. This means that expressions can now have side effects. In what contexts are side-effect-ful expressions allowed? In what order are side effects run? Suppose I have a query of the form `a + b` where `a` has side effects and `b` throws an error. Are there any guarantees about whether or not the side effects happen?

    ### Joe Response
    I was under the impression that these limits hadn't been relaxed rather they're just no longer reflected in the protobuf structure. This is probably not a good thing because it might make it a bit tougher to make a client but if they've truly been relaxed then I think it's a terrible thing.
    ### Mlucy Response
    We are, in fact, keeping most of the constraints but enforcing them on the server instead.  The reason for this is that when someone writing a client makes a mistake when constructing a highly-constrained protobuf--say, they forget to include a required term or try to store the wrong type in something--the protobuf library for their language has to decide what to do.  It turns out that many protobuf libraries aren't so good, and will do a variety of wacky things.  This makes it really hard to report errors back to the user--sometimes they just get back "bad protobuf; client is buggy" (since our conforming protobuf implementation will refuse to parse a malformed protobuf from a nonconforming client implementation), sometimes the protobuf library throws an inscrutable internal error, and sometimes the protobuf library just coerces types or something and constructs a query they didn't intend.  It's much better to enforce these constraints on the server, where we have control over what happens and how errors are reported.

* I think that foreach and map are equivalent now that we have side effects.

**mlucy**: Even if we were to allow for write queries inside of maps, foreach would be more efficient because it would discard the results.

* This way of doing backtraces is way better than what we had before.

* A few syntactic nit-picks: `CONTINUE` and `STOP` only make sense at the top level, so I'd rather just put them there. `Query` would have an enum that could be `START`, `CONTINUE`, or `STOP`, and if it was `START` then it would also have a `Term`. `FUNC` is also a little funky. It isn't as bad as `CONTINUE` and `STOP` because it syntactically resembles a first-class function, but the way its parameter names are passed is inconsistent with everything else. Honestly, I'd prefer `repeated string func_params`, but that's not great either.

**mlucy**: I just broke out the RQL data types into a separate message, so the FUNC thing is no longer a problem -- Func takes an array, which can only contain other data types (rather than an arbitrary term), so we'll know the strings it uses before running the query.  I'm ambivalent about where to put CONTINUE and STOP; what do other people think?

* `LET` should use `optargs` rather than an object parameter so that the names that it binds will be determined statically. If the name to be bound is decided at runtime, then optimization and type checking become very difficult.

We've developed an ad hoc type system; let's be a bit more formal about it. So far it seems to be this: `RQL` is the union of `OBJECT`, `BOOL`, `STR`, `NUMBER`, and `ARRAY`. `Table` is a subset of `Selection`, which is a subset of `Stream`. `Stream` and `ARRAY` are subsets of `Sequence`. If we allow single-row selections, we should have a separate type for that (although Joe disagrees, and he and I have already argued about this ad nauseum). `Variable` is not a type; all variables have type `RQL`. `FUNC (arity 1)`, `FUNC (arity 2)`, etc. and `DB` can't be implicitly converted to anything. Unless I'm missing something, all `FUNC`s take and return `RQL`, and only `RQL` can be bound to variables. This is fine for now. In fact, we get terrible performance if `Stream` can be bound to a variable or passed to a function, so this is a good thing. We should document all this stuff about the type system somewhere.

**mlucy**: Here's the "type" system in my head (where `-->` means "decays to"):
```
DB
Func
Table --> Multi_Selection --> Stream --> Sequence
Array -------------------------------/
Num
Str
Single_Selection --> Obj
Bool
Null
```

This is a little different from a real static type system, though, because we have functions which can return any of a set of types.  For example, `r.js` returns (Array | Num | Str | Obj | Bool | Null) (i.e. the JSON types).  Some functions take only a restricted subset of that, though (e.g. `r.merge`).  Some of these constraints we can check at compile-time, and some we can only check at run-time.

## Feedback from Etienne

* This looks a lot better and easier than before!

* +1 for single row selections, I use them very often on SQL databases.

* It's not clear how write queries work. The comments say that FOREACH "executes the array of terms that FUNC returns" but the return value of writes are OBJECTs that "contain data about number of errors".

    ### Joe Response
    This seems like a bit of the confusion that stems from Tim's comment about where write queries go.
    ### Mlucy Response
    The way this works right now is that foreach executes the write queries, and then adds up all the errors into one big object and returns that.

* Would it be possible to bind a function and use it inside javascript code?

**mlucy**: This sounds hard with our current architecture.

## Feedback from rntz

Like tim I'm concerned that this representation makes too much possible. In particular, does `VAR` really take an arbitrary `Term` of type `STR` as an argument? Could it take a `BRANCH` term as an argument, eg. `VAR(BRANCH(VAR(DATUM("foo")), DATUM("bar"), DATUM("baz")))`? That makes typechecking very difficult. Similar considerations apply to `PLUCK`, etc.

I have to assume this *isn't* what was intended, and that the `STR` argument to `VAR` *has* to be a `DATUM`. If so, please document where operators expect arbitrary *expressions* of type foo versus where they require only a literal *datum* of type foo.

Otherwise, it looks much cleaner than the old monstrosity. It puts a lot of the burden of well-formedness-checking on the receiving end rather than in the structure of the protobuf, but I think that's a good idea, because protobufs aren't very good at specifying complex constraints.

## Feedback from coffeemug

I'd like to add another proposal -- have a crystal clear separation between core primitives and secondary primitives in the spec. That is, have things like joins, possibly lets, etc. be implemented in the server itself, but make it crystal clear that these are lambdas to be funcalled (though the clients will expose these things directly, without having to type 'call'). This would be a rethinkdb standard library if you will. I don't see the point of including joins, let, etc. in the spec as core primitives, but also don't like the idea of having to reimplement them every time in the client.

Since this *will* become more and more important as the language develops, having a good separation between core primitives and the standard libraries (which we can specify outside of the protobuf spec) sounds like a really good idea to me. I believe JD also proposed a similar idea above (though he didn't extrapolate).

Also, ideally, we'd be able to actually implement this as a series of rewrite rules (though we may choose to actually write down executable rules in C++ for simplicity).

Also, another note: I think we should drop to_array and have a CAST term that casts any type to any other type. We can then choose internally which casts to implement. We should also add a matching TYPEOF term.


## Feedback from flipchart

I have a couple of questions on the versioning: 
* Will a release of RethinkDB support multiple versions of the RQL proto spec?
* (If so) When will a version of the spec be deprecated and removed?
* Could we get some sort of call to determine if a RethinkDB server supports a version of the spec, so that it can be reported to the user if it is not supported

I really like the new spec (especially compared to the previous one). I like that the recursion has been simplified to just 2 messages. However, I do feel like the [Term] message is playing a dual role, which might be confusing, but more so it just feels a bit off. I might be out of line on the below, but I thought I'd include it anyway to see what your thoughts are. I have put together a modified version of the spec which is centered around function calls. 

```c
message Query {
    required Function query = 1;
    required uint64 token   = 2;
    option bool noreply     = 3 [default = false]; // CURRENTLY IGNORED, NO SERVER SUPPORT
};


message Function {
    // Note that I have replaced the [TermType] enum with a string. This allows for 
    // the number of supported functions to change without impacting the spec version. 
    // It also opens up the door to having user implemented functions as 3rd party add-ons
    // to the server
    required string name = 1;

    message Argument {
    	enum ArgumentType {
	    R_NULL   = 1;
	    R_BOOL   = 2;
	    R_NUM    = 3;
	    R_STR    = 4;
	    R_FUNC   = 5;
	};

    	required ArgumentType type   = 1;
    	optional string argumentName = 2; // This supports optional arguments, as well as named positional arguments

    	optional bool r_bool         = 3;
    	optional double r_num        = 4;
    	optional string r_str        = 5;
    	optional Function r_func     = 6;
    }

    repeated Argument args = 2;
}
```

An example using the spec from above:


    r.table("tbl").insert({'id': 0}, {'id': 1, name: 'Star Trek'})

```c
Function {
	name="insert"
	args = [
		Argument {
			type = R_FUNC
			r_func = Function {
				name = "table"
				args = [
					Argument {
						type = R_STR
						r_str = "tbl"
					}
				]
			}
		},
		Argument {
			type = R_FUNC
			r_func = Function {
				name = "object"
				args = [
					Argument = {
						type = R_FUNC
						r_func = Function {
							name = "AssocPair"
							args = [
								Argument {
									type = R_STR
									r_str = "id"
								},
								Argument {
									type = R_NUM
									r_num = 0
								}
							]
						}
					}
				]
			}
		},
		Argument {
			type = R_FUNC
			r_func = Function {
				name = "object"
				args = [
					Argument = {
						type = R_FUNC
						r_func = Function {
							name = "AssocPair"
							args = [
								Argument {
									type = R_STR
									r_str = "id"
								},
								Argument {
									type = R_NUM
									r_num = 1
								}
							]
						}
					},
					Argument = {
						type = R_FUNC
						r_func = Function {
							name = "AssocPair"
							args = [
								Argument {
									type = R_STR
									r_str = "name"
								},
								Argument {
									type = R_STR
									r_str = "Star Trek"
								}
							]
						}
					}
				]
			}
		}
	]
}
```

To me, the spec looked quite LISPy, below is what the above looks like in LISP notation. I do feel like this could even be a replacement for protobuf.

```c
(insert // Function.name = insert
	// Argument.type = r_func
	(table // Function.name = table
		// Argument.type = r_str
		"tbl"
	)
	// Argument.type = r_func
	(object // Function.name = object
		// Argument.type = r_func
		(assocPair # Function.name = assocPair
			// Argument.type = string
			"id"
			// Argument.type = int
			0
		)
	)
	(object
		(assocPair
			"id"
			1
		)
		(assocPair
			"name"
			"Star Trek"
		)
	)
)
```