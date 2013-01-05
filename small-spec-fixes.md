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

* There are a few cases where it seems we specify Array where Sequence would be more correct

* Insert currently takes an array of rows to insert (this is quite possibly one of those cases where it should take a Sequence rather than an array). We may wish to change that to one of two other options:
  - Insert is variatic in the number of rows it takes
  - Insert is polymorphic, taking either a single row or a sequence of rows to insert
  - **mlucy**: Ah, I remember why I did this now.  I think we want INSERT to take a sequence (which might be an array).  This way people can write:
```ruby
tbl1.insert(tbl2.filter{...})
```

* Can we consider making FUNC variatic rather than taking an array of arguments?
**mlucy**: mild preference for continuing to take an array of arguments, but I don't feel that strongly.  It feels more natural to me, it's what Common Lisp does, and it's slightly easier to implement because we then have the rule that only the last arguments to a function can be of variable number (which is easier to specify for type signatures, and also the way Common Lisp does it).

* The discussion petered out but we seemed to have settled on making the base in reduce optional.
**mlucy**: No objections.

* Is slice inclusive in the right extent?
**mlucy**: Yes.

* Should orderby take an arbitrary function? The `r.asc` and `r.dsc` wrappers can return a comparison function given an attribute and the driver can automatically wrap string arguments with `r.asc`
**mlucy**: I think we decided to split this into two functions: ORDERBY, which can only order by a primary key but which is efficient, and SORT, which takes an arbitrary function.