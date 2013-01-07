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

* Can we consider making FUNC variatic rather than taking an array of arguments?
**mlucy**: mild preference for continuing to take an array of arguments, but I don't feel that strongly.  It feels more natural to me, it's what Common Lisp does, and it's slightly easier to implement because we then have the rule that only the last arguments to a function can be of variable number (which is easier to specify for type signatures, and also the way Common Lisp does it).

 - **wmrowan**: My preference is based on a desire to treat user defined functions in the same way that we treat builtin functions. Our builtin functions are not defined as taking a single ARRAY of arguments. Furthermore, FUNCALL takes a FUNC and then some number of arguments, not a FUNC and then an ARRAY of arguments to apply to that FUNC. It's not hard to implement in either case but I found it was more intuitive to apply the arguments directly than to wrap them up in an ARRAY first before then applying the ARRAY to the function.

* The discussion petered out but we seemed to have settled on making the base in reduce optional.
**mlucy**: No objections.

* Is slice inclusive in the right extent?
**mlucy**: Yes.

* Should orderby take an arbitrary function? The `r.asc` and `r.dsc` wrappers can return a comparison function given an attribute and the driver can automatically wrap string arguments with `r.asc`
**mlucy**: I think we decided to split this into two functions: ORDERBY, which can only order by a primary key but which is efficient, and SORT, which takes an arbitrary function.

 - **wmrowan**: We've been talking about that for a while and so far haven't done it. If we are going to let's just do it now. ORDERBY currently takes a string giving the key for the index to use (currently restricted to just the primary index). Since the whole point of ORDERBY vs. SORT is O(n) performance from using an index I think we should just get rid of the secondary sort feature of ORDERBY. If you then do a SORT that takes advantage of the mostly pre-sorted state of the stream you can get similar behavior with the expected performance of O(n + n m log(m)) where m is the size of common value groupings after the first pass. When using the primary key m will be 1 since primary keys must be unique. The other complication here is that our secondary indices are not necessarily based on a field value but on arbitrary functions. How then do we refer to the secondary index to use for the ORDERBY? If we choose not to support secondary indices at all then the argument to ORDERBY becomes completely useless and we should get rid of it (except for maybe an optional flag for ascending or descending). One last option to keep in mind is to simply replace ORDERBY with a SORT function that takes an arbitrary function. The drivers could still support ORDERBY as sugar for SORT by field value. In this case, our purported future optimizer would be responsible for determining that a SORT could be sped up by using an index (primary or otherwise). This is already how our future secondary indicies are suppose to speed up queries in general and neatly gets around the problem of just how one is supposed to refer to an index.