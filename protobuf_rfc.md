```c
// Process: First send the magic number 0xaf61ba35, then send `Query`                                                                                                                                                                                                           
// protobufs and wait for `Response` protobufs with the same token.

// TODO: add example flow here. Show a simple python/js/whatever query,
// to, say, insert a document, and show example protobuf going out and
// coming back.

// A query consists of a [Term] to evalueate and a unique-per-connection                                                                                                                                                                                                        
// [token].  You will later get a response with the same [token].

// TODO: I'd add a litle more information here. Explain what tokens are
// for, what terms are, and give one or two example terms.

// TODO(maybe): you're free to dismiss this as feature creeping but this 
// might be a nice time to add a noreply flag on the Query message that
// way it would be possible to easily implement connection pools which
// greatly increase performance. We wouldn't have to actually respect 
// that flag yet it just might be nice to get it in the API now while we're 
// changing it.

message Query {
    required Term query = 1;
    required int64 token = 2;
};

// You get back a response with the same [token] as your query.                                                                                                                                                                                                                 
message Response {
    enum ResponseType {
        // These response types indicate success.                                                                                                                                                                                                                               
        // TODO: you reference meta queries, but what are they? Also, we should rename
        // them to something more natural -- AdminQuery or perhaps DDLQuery or something.
        SUCCESS_EMPTY   = 1; // Query succeeded but returned nothing (e.g. meta queries).                                                                                                                                                                                       
        SUCCESS_JSON    = 2; // Query returned a single JSON Object.                                                                                                                                                                                                            
        SUCCESS_STREAM  = 3; // Query returned a stream of JSON objects.                                                                                                                                                                                                        
        SUCCESS_PARTIAL = 4; // Query returned a partial stream of JSON objects.                                                                                                                                                                                                
                      	     // If you send a query with the term [CONTINUE] and                                                                                                                                                                                                
                             // the same token as this response, you will get                                                                                                                                                                                                   
                      	     // more of the stream.  Keep sending [CONTINUE]                                                                                                                                                                                                    
                             // until you get back [SUCCESS_STREAM].                                                                                                                                                                                                            

        // These response types indicate failure.             
        // TODO: add more info. What does it mean for a client to misbehave, not
        // the user, what are type checking and runtime errors.                                                                                                                                                                                                                  
        CLIENT_ERROR  = 16; // Means the client is misbehaving, not the user.                                                                                                                                                                                                   
        TYPE_ERROR    = 17; // Means the query failed during type checking.                                                                                                                                                                                                     
        RUNTIME_ERROR = 18; // Means the query failed at runtime.                                                                                                                                                                                                               
    };
    required ResponseType type = 1;
    required int64 token = 2;     // TODO: say it's the same token you passed to [Query]
    // TODO: what exactly is a json object? An ascii pretty printed json,
    // or something else? Can it be parsed by any json library?
    // TODO: don't say "on X", say "when response type ([type]) is X"
    repeated string response = 3; // Contains 1 JSON Object on [SUCCESS_JSON], n                                                                                                                                                                                                
                                  // JSON Objects on [SUCCESS_PARTIAL] or                                                                                                                                                                                                       
                                  // [SUCCESS_STREAM], or 1 error message.                                                                                                                                                                                                      

    // TODO: add more info explaining what a backtrace is and what it's for.
    message Frame { // A fram of the backtrace.                                                                                                                                                                                                                                 
        enum FrameType {
            // TODO: what's the difference between the two?
            POS = 1; // Error occured in a positional argument.                                                                                                                                                                                                                 
            OPT = 2; // Error occured in an optional argument.                                                                                                                                                                                                                  
	};
        required FrameType type = 1;
        // Again, need some details of how the whole shebang works
        optional int64 pos = 2;  // The position of the positional argument.                                                                                                                                                                                                    
        optional string opt = 3; // The name of the optional argument.                                                                                                                                                                                                          
    };
    // Also, an example backtrace would be nice here
    repeated Frame backtrace = 4; // Contains n [Frame]s when you get back an error.                                                                                                                                                                                            
};

// TODO: we get json as a string, but send values as special terms, explain why.
// A term is either a builtin type (NULL, BOOL, NUMBER, STRING), or an operator.

// TODO: I'm not sure what you mean here by 'corresponding name'. Add an "e.g."                                                                                                                                                                                     
// If you have a builtin type, its data is stored in the optional member with                                                                                                                                                                                                   
// the corresponding name.  If you have an operator, its positional arguments                                                                                                                                                                                                   
// are stored in [args] and its optional arguments are stored in [optargs].  For                                                                                                                                                                                                
// example, the following query:                                                                                                                                                                                                                                                
// ```ruby                                                                                                                                                                                                                                                                      
// r.table('tbl', {:use_outdated => true}).insert([{:id => 0}, {:id => 1}])                                                                                                                                                                                                     
// ```                                                                                                                                                                                                                                                                          
// would turn into:                                                                                                                                                                                                                                                             
// (Term (type INSERT)                                                                                                                                                                                                                                                          
//   (args ((Term (type TABLE)                                                                                                                                                                                                                                                  
//            (args ((Term (type R_STR) (r_str "tbl"))))                                                                                                                                                                                                                        
//            (optargs (("use_outdated" (Term (type R_BOOL) (r_bool true))))))                                                                                                                                                                                                  
//          (Term (type R_ARRAY)                                                                                                                                                                                                                                                
//            (args ((Term (type R_OBJECT) (optargs (("id" 0))))                                                                                                                                                                                                                
//                   (Term (type R_OBJECT) (optargs (("id" 1))))))))))                                                                                                                                                                                                          
message Term {
    enum TermType {
        // Builtin JSON types.  We use the `R_` prefix to avoid name conflicts.                                                                                                                                                                                                 
        R_NULL = 1;
        R_BOOL = 2;
        R_NUM  = 3;
        R_STR  = 4;

        // Compound JSON types.                                                                                                                                                                                                                                                 
        R_ARRAY  = 5; // Entries are stored in [args] below.                                                                                                                                                                                                                    
        R_OBJECT = 6; // Entries are stored in [optargs] below.                                                                                                                                                                                                                 

        // Other Compound types
        // TODO: this notation is confusing to all non-Haskell people.
        // I'd add a little more info about what each of these things
        // do, where the entries are stored (e.g. args vs optargs),
        // and what they're for. E.g. what does ERROR do? VAR?
        // IMPLICIT_VAR? JAVASCRIPT? Why have JSON instead of terms? etc.                                                                                                                                                                                                                                                 
        VAR          = 10; // STR -> Variable                                                                                                                                                                                                                                   
        JSON         = 11; // STR -> JSON                                                                                                                                                                                                                                       
        JAVASCRIPT   = 12; // STR -> Javascript Function                                                                                                                                                                                                                        
        ERROR        = 13; // STR -> Error                                                                                                                                                                                                                                      
        IMPLICIT_VAR = 14; // -> Variable                                                                                                                                                                                                                                       

        // Data Operators
        // TODO: same here, explain what all of these are for
        // what they do, have better arguments notation                                                                                                                                                                                                                                                       
        DB         = 15; // STR -> DB                                                                                                                                                                                                                                           
        TABLE      = 16; // STR, DB -> Table                                                                                                                                                                                                                                    
                         // Optargs: use_outdated (BOOL)                                                                                                                                                                                                                        
        GET_BY_KEY = 17; // Table, STR -> JSON                                                                                                                                                                                                                                  
                         // Optargs: attribute (STR)                                                                                                                                                                                                                            

        // Simple JSON Ops 
        // TODO: same here -- what's JSON...? What happens if I pass
        // only one argument? etc.                                                                                                                                                                                                                                                    
        EQ  = 18; // JSON... -> BOOL                                                                                                                                                                                                                                            
        NE  = 19; // JSON... -> BOOL                                                                                                                                                                                                                                            
        LT  = 20; // JSON... -> BOOL                                                                                                                                                                                                                                            
        LE  = 21; // JSON... -> BOOL                                                                                                                                                                                                                                            
        GT  = 22; // JSON... -> BOOL                                                                                                                                                                                                                                            
        GE  = 23; // JSON... -> BOOL                                                                                                                                                                                                                                            
        NOT = 24; // BOOL -> BOOL                                                                                                                                                                                                                                               
        ADD = 25; // ARRAY... -> ARRAY                                                                                                                                                                                                                                          
                  // NUM... -> NUM                                                                                                                                                                                                                                              
        SUB = 26; // NUM... -> NUM                                                                                                                                                                                                                                              
        MUL = 27; // NUM... -> NUM                                                                                                                                                                                                                                              
        DIV = 28; // NUM... -> NUM                                                                                                                                                                                                                                              
        MOD = 29; // NUM, NUM -> NUM                                                                                                                                                                                                                                            

        // JSON Array Ops                                                                                                                                                                                                                                                       
        ARRAYAPPEND = 30; // ARRAY, JSON -> JSON                                                                                                                                                                                                                                
        SLICE       = 31; // Sequence -> Sequence                                                                                                                                                                                                                               
                          // Optargs: left_extent (NUM), right_extent (NUM)                                                                                                                                                                                                     

        // JSON Object Ops                                                                                                                                                                                                                                                      
        GETATTR  = 32; // OBJECT, STR -> JSON                                                                                                                                                                                                                                   
        CONTAINS = 33; // OBJECT, STR -> BOOL                                                                                                                                                                                                                                   
        PICK     = 34; // OBJECT, STR... -> OBJECT                                                                                                                                                                                                                              
        UNPICK   = 35; // OBJECT, STR... -> OBJECT                                                                                                                                                                                                                              
        MERGE    = 36; // OBJECT, OBJECT -> OBJECT                                                                                                                                                                                                                              

        // Sequence Ops                                                                                                                                                                                                                                                         
        PLUCK              = 37; // Sequence, STR... -> Sequence                                                                                                                                                                                                                
        WITHOUT            = 38; // Sequence, STR... -> Sequence                                                                                                                                                                                                                
        BETWEEN            = 39; // Sequence -> Sequence                                                                                                                                                                                                                        
                                 // Optargs: left_bound (JSON), right_bound (JSON)                                                                                                                                                                                              
        REDUCE             = 40; // Sequence, JSON, LAMBDA (arity 2) -> JSON                                                                                                                                                                                                    
        MAP                = 41; // Sequence, LAMBDA (arity 1) -> Sequence                                                                                                                                                                                                      
        FILTER             = 42; // Sequence, LAMBDA (arity 1) -> Sequence                                                                                                                                                                                                      
        CONCATMAP          = 43; // Sequence, LAMBDA (arity 1) -> Sequence                                                                                                                                                                                                      
        ORDERBY            = 44; // Sequence, ARRAY -> Sequence                                                                                                                                                                                                                 
        DISTINCT           = 45; // Sequence -> Sequence                                                                                                                                                                                                                        
        COUNT              = 46; // Sequence -> NUM                                                                                                                                                                                                                             
        UNION              = 47; // Sequence... -> Sequence                                                                                                                                                                                                                     
        NTH                = 48; // Sequence, NUM -> JSON                                                                                                                                                                                                                       

        // TODO: the whole LAMBDA arity 1, etc. thing here and elsewhere
        // is really confusing. What do all these operations do,
        // how are they called? We need examples here! 

        GROUPED_MAP_REDUCE = 49; // LAMBDA (arity 1), LAMBDA (arity 1), LAMBDA (arity 2)                                                                                                                                                                                        
                                 // -> OBJECT                                                                                                                                                                                                                                   
        INNER_JOIN         = 50; // Sequence, Sequence, LAMBDA (arity 2) -> Sequence                                                                                                                                                                                            
        OUTER_JOIN         = 51; // Sequence, Sequence, LAMBDA (arity 2) -> Sequence                                                                                                                                                                                            
        EQ_JOIN            = 52; // Sequence, Sequence -> Sequence                                                                                                                                                                                                              
                                 // Optargs: left_attr (STR), right_attr (STR)                                                                                                                                                                                                  

        // Conversion Ops                             
        // TODO: what are they for?                                                                                                                                                                                                                          
        STREAM_TO_ARRAY = 53; // Stream -> ARRAY                                                                                                                                                                                                                                
        ARRAY_TO_STREAM = 54; // ARRAY -> Stream                                                                                                                                                                                                                                

        // Write Ops (the OBJECTs contain data about number of errors etc.)                                                                                                                                                                                                     
        UPDATE  = 55; // Selection, LAMBDA (arity 1) -> OBJECT                                                                                                                                                                                                                  
        DELETE  = 56; // Selection -> OBJECT                                                                                                                                                                                                                                    
        MUTATE  = 57; // Selection, LAMBDA (arity 1) -> OBJECT                                                                                                                                                                                                                  
        INSERT  = 58; // Table, Sequence -> OBJECT                                                                                                                                                                                                                              
                      // Optargs: upsert (BOOL)                                                                                                                                                                                                                                 
        FOREACH = 59; // Sequence, LAMBDA (arity 1) -> OBJECT                                                                                                                                                                                                                   
                      //           ^^^^^^ should return an array of write operations                                                                                                                                                                                            

        // Meta Ops                
        // TODO: I don't think it's clear these return bottom                                                                                                                                                                                                                                             
        DB_CREATE    = 60; // STR ->                                                                                                                                                                                                                                            
        DB_DROP      = 61; // STR ->                                                                                                                                                                                                                                            
        DB_LIST      = 62; // STR -> ARRAY                                                                                                                                                                                                                                      
        TABLE_CREATE = 63; // DB, STR ->                                                                                                                                                                                                                                        
                           // Optargs: datacenter (STR), primary_key (STR),                                                                                                                                                                                                     
                           //          cache_size (NUM)                                                                                                                                                                                                                         
        TABLE_DROP   = 64; // DB, STR ->                                                                                                                                                                                                                                        
        TABLE_LIST   = 65; // DB -> ARRAY                                                                                                                                                                                                                                       

        // Control Operators                                                                                                                                                                                                                                                    
        LET    = 66; // OBJECT, Term -> Term                                                                                                                                                                                                                                    
                     // ^^^^^^ Variable bindings                                                                                                                                                                                                                                
        BRANCH = 67; // BOOL, Term, Term -> Term                                                                                                                                                                                                                                
        ANY    = 68; // BOOL... -> BOOL (short-circuits like [or])                                                                                                                                                                                                              
        ALL    = 69; // BOOL... -> BOOL (short-circuits like [and])                                                                                                                                                                                                             

////////////////////////////////////////////////////////////////////////////////                                                                                                                                                                                                
////////// Special Terms                                                                                                                                                                                                                                                        
////////////////////////////////////////////////////////////////////////////////                                                                                                                                                                                                
        // LAMBDA should only be present in things like map or update.  We do                                                                                                                                                                                                   
        // *not* have first-class functions (at least right now).                                                                                                                                                                                                               
        // TODO: this needs examples. Also, you need to inform them we can't
        // currently bind lambda to a variable in let, because this isn't
        // actually lambda.
        LAMBDA = 70; // ARRAY, Term -> ARRAY -> Term                                                                                                                                                                                                                            

        // Query Ops                                                                                                                                                                                                                                                            
        CONTINUE = 71; // Send with the token of the query to continue.                                                                                                                                                                                                         
        STOP     = 72; // Send with the token of the query to stop.                                                                                                                                                                                                             
    };
    required TermType type = 1;

    // TODO: confusing -- explain what you mean
    // These are only used by the associated builtin JSON types.                                                                                                                                                                                                                
    optional bool      r_bool = 2;
    optional double    r_num  = 3;
    optional string    r_str  = 4;

    repeated Term args = 7;
    message AssocPair {
        required string key = 1;
        required Term val   = 2;
    };
    repeated AssocPair optargs = 8;
};
```

## Bill's Feedback
* The order token should be an sint64. Just in64 will use zig zag encoding and thus be less efficient when order tokens are only positive numbers (which they will be for smart implementations)
* I would also say that protubfs provides efficient serialialization across many languages, a wheel that we would have to reinvent if we used our own serialization format. It also prevents a whole class of errors that driver implementers would otherwise have to worry about by providing them with a compiler enforced spec for the wire protocol.
* I would also say (in "about our thought process") that we saw right now as the last best opportunity to introduce a big change like this. That we are committed as part of company culture to avoiding technical debt. That we couldn't let something like this stand despite the headache of changing the core of our protocol after public release.
* We should introduce the type hierarchy and type annotation system used in the spec at the top in a big comment. What these types mean is probably going to be the biggest source of confusion when people first see this.
* This is also probably the best chance we're going to get to change the behavior of meta queries. Having them return nothing is still confusing. We can then get rid of the success empty type. You should get JSON clearly explaining what happened on both success and failure. If the programmer wants to ignore what that JSON says then that's her prerogative.
* I kind of like how R_ARRAY is kind of like a function that bundles it's arguments into an array. Similarly with all the primitives. Thus everything is united in the simple framework of OP [args...] including construction of basic types. :)
* We should be explicit about extensibility in the spec. We should explicitly reserve ids for third party extensions with an "extensions" declaration. We should also explicitly reserve ids for future internal extensions (such as a primitive integer or date datatype).

And that's all I got for now. Cleaning up technical debt is fun!

## Joe's Feedback

* I made a comment above but I'll make it here too so it's tied to me:
TODO(maybe): you're free to dismiss this as feature creeping but this 
might be a nice time to add a noreply flag on the Query message that
way it would be possible to easily implement connection pools which
greatly increase performance. We wouldn't have to actually respect 
that flag yet it just might be nice to get it in the API now while we're 
changing it.

* I think given that we're making this ready for public consumption now is
probably the time to add some versioning information to the spec. To avoid
cryptic error messages in clients.

* I'm a little bit confused about which fields are present in a lambda.
Could we have some examples? Why do we need the restriction that lambdas 
only work inside map etc. wouldn't it be possible to have them work anywhere
and maybe even allow us to get rid of let and have only lambda?
People still can't make infinite loops I believe because they can't bind
lambdas to variables.