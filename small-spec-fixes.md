We need a formal type hierarchy and specify it in the protobuf. These are the types I'm aware of:
```
Anything
  Database
  Function
  Datum
    Object
      Selection
    String
    Number
    Bool
    Null
    Array
  Sequence
    Stream
      Selection
        Table
    Array
```

**mlucy**: an Array is both a sequence and a Datum.  I also think we shouldn't expose the concept of streams to the user -- we need to distinguish between lazy and eager sequences internally, but the user doesn't need to know that we have a separate type.

**wmrowan**: I have Array under both. I'm thinking that we only really want to expose Sequence and Array to the user. It can be implicit that some sequences 'remember' where they came from and that modifications to them modify the original table. We can try to come up with a hard set of rules defining what transformations preserve and what transformations destroy this 'memory' but honestly that seems more complicated than the easy intuition developers would otherwise rely on.

* There are a few cases where it seems we specify Array where Sequence would be more correct

* Insert currently takes an array of rows to insert (this is quite possibly one of those cases where it should take a Sequence rather than an array). We may wish to change that to one of two other options:
  - Insert is variatic in the number of rows it takes
  - Insert is polymorphic, taking either a single row or a sequence of rows to insert
  - **mlucy**: Ah, I remember why I did this now.  I think we want INSERT to take a sequence (which might be an array).  This way people can write:
```ruby
tbl1.insert(tbl2.filter{...})
```
  - **wmrowan** Makes sense. Can it be polymorphic then? The common case (I assume) is inserting a single document so it would be nice to support it directly in the spec.

* SLICE should always take two numbers rather than having them be optional.

* Can we consider making FUNC variatic rather than taking an array of arguments?
**mlucy**: mild preference for continuing to take an array of arguments, but I don't feel that strongly.  It feels more natural to me, it's what Common Lisp does, and it's slightly easier to implement because we then have the rule that only the last arguments to a function can be of variable number (which is easier to specify for type signatures, and also the way Common Lisp does it).

 - **wmrowan**: My preference is based on a desire to treat user defined functions in the same way that we treat builtin functions. Our builtin functions are not defined as taking a single ARRAY of arguments. Furthermore, FUNCALL takes a FUNC and then some number of arguments, not a FUNC and then an ARRAY of arguments to apply to that FUNC. It's not hard to implement in either case but I found it was more intuitive to apply the arguments directly than to wrap them up in an ARRAY first before then applying the ARRAY to the function.

 - **mlucy**: The difference is that with funcall the variable number of arguments is still at the end (i.e. there are no arguments after the variable number of arguments).  I don't know of any language that lets you have a variable number of arguments followed by a final argument, so it seems strange to me.  Also, this convention for both FUNC and FUNCALL lines up with how Common Lisp does it:
```lisp
(setf func (lambda (a b c) (+ a b c))) ; arguments are in a list
(funcall func a b c) ; arguments are not in a list
```

* The discussion petered out but we seemed to have settled on making the base in reduce optional.
**mlucy**: No objections.

* Is slice inclusive in the right extent?
**mlucy**: Yes.

* Should orderby take an arbitrary function? The `r.asc` and `r.dsc` wrappers can return a comparison function given an attribute and the driver can automatically wrap string arguments with `r.asc`
**mlucy**: I think we decided to split this into two functions: ORDERBY, which can only order by a primary key but which is efficient, and SORT, which takes an arbitrary function.

 - **wmrowan**: We've been talking about that for a while and so far haven't done it. If we are going to let's just do it now. ORDERBY currently takes a string giving the key for the index to use (currently restricted to just the primary index). Since the whole point of ORDERBY vs. SORT is O(n) performance from using an index I think we should just get rid of the secondary sort feature of ORDERBY. If you then do a SORT that takes advantage of the mostly pre-sorted state of the stream you can get similar behavior with the expected performance of O(n + n m log(m)) where m is the size of common value groupings after the first pass. When using the primary key m will be 1 since primary keys must be unique. The other complication here is that our secondary indices are not necessarily based on a field value but on arbitrary functions. How then do we refer to the secondary index to use for the ORDERBY? If we choose not to support secondary indices at all then the argument to ORDERBY becomes completely useless and we should get rid of it (except for maybe an optional flag for ascending or descending). One last option to keep in mind is to simply replace ORDERBY with a SORT function that takes an arbitrary function. The drivers could still support ORDERBY as sugar for SORT by field value. In this case, our purported future optimizer would be responsible for determining that a SORT could be sped up by using an index (primary or otherwise). This is already how our future secondary indicies are suppose to speed up queries in general and neatly gets around the problem of just how one is supposed to refer to an index.

* How do we feel about adding a DEFAULT or CATCH function that replaces any error encountered in evaluating the first argument with the value of the second? We briefly talked about this when discussing the question of missing fields in a filter and while I was assured that this is something we were planning on I have not seen any documentation relating to it. If this is indeed something we want I think we should get the ball rolling now.

* BETWEEN seems poorly defined to me. It takes a sequence and an optional left bound and optional right bound returning "elements of the sequence between two values". That works fine if you have a sequence of primitive values but the main use for this I assume is to get a range of values from a table based on a primary or secondary index. How would I do this under this definition? I could map out just the primary key from the table and then do a between but then I only get the key (not the full rows) and I loose the whole supposed advantage of between, i.e. using the index to efficiently get a range. As is, this is no better than a limited filter.

## Formal typing spec

The type hierarchy (as seen by users):
```
Top
  DATUM
    NULL
    BOOL
    NUMBER
    STRING
    OBJECT
      SingleSelection
    ARRAY
  Sequence
    ARRAY
    Stream
      Selection
        Table
  Database
  Function
Error
```
Selections are implicit, i.e. the type system is not responsible for enforcing that updates etc. are applied to sequences or objects that come directly from a table. The runtime will throw an error if it is not possible to determine the source table for an update.

Literal arguments are prefixed with a `!` (e.g. `!STRING -> DATABASE`), otherwise we accept any Term that evaluates to that type.

Variable arguments must be last and are postfixed with `...` (e.g. `FUNC, DATUM... -> DATUM`)

FUNC arity is given within parens after the FUNC token (e.g. `FUNC(2), DATUM, DATUM -> DATUM`)

Optional arguments are specified after positional arguments using what is essentially JavaScript (not JSON) object literal notation (e.g. `SEQUENCE, {left:NUMBER, right:NUMBER} -> DATUM`)

Polymorphic functions are specified by multiple lines beginning with `|` for each alternative. e.g.
```
| DATUM -> OBJECT
| SEQUENCE -> OBJECT
```
I'm not sure about using a `|` for the first line as well. It's not typical but has nice symmetry to it and clue's the parser into the fact that more options are coming.

And that's basically it. There are really only a few changes in syntax that hopefully are a bit more compact and parse-able than what we had before. Some of the syntactic elements may result in a slight loss of readability but this is compensated for by an improvement in readability that comes from having a less verbose syntax.

### mlucy ###
I think we should keep track of selections in the type spec.  We do that right now and I think it's really helpful, because users might not know what preserves the selection property.  The rule is that if you have a selection, `filter`, `slice`, and `between` preserve the selection property.

## Functions that bind the implicit var ##
filter
map
concat_map
update
replace