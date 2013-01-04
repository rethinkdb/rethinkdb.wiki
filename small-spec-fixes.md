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

There are a few cases where it seems we specify Array where Sequence would be more correct

Insert currently takes an array of rows to insert (this is quite possibly one of those cases where it should take a Sequence rather than an array). We may wish to change that to one of two other options:
  Insert is variatic in the number of rows it takes
  Insert is polymorphic, taking either a single row or a sequence of rows to insert

Can we consider making FUNC variatic rather than taking an array of arguments?

The discussion petered out but we seemed to have settled on making the base in reduce optional.

Is slice inclusive in the right extent?