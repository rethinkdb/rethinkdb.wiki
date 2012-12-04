The actual spec is here: [[protobuf_rfc_raw_spec]]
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

**mlucy**: So, spec-wise, just like what we have now but we give some of the operations (ones that aren't "built-in") higher numbers?

~~Also, another note: I think we should drop to_array and have a CAST term that casts any type to any other type. We can then choose internally which casts to implement. We should also add a matching TYPEOF term.~~


## Feedback from flipchart

I have a couple of questions on the versioning: 
* Will a release of RethinkDB support multiple versions of the RQL proto spec?

**mlucy**: Perhaps in the future once we have customers who might depend on it.  Right now, no, the old spec will just be dumped immediately.  (This will be a painful transition, which is why we're doing it early.)

* (If so) When will a version of the spec be deprecated and removed?
* Could we get some sort of call to determine if a RethinkDB server supports a version of the spec, so that it can be reported to the user if it is not supported

**mlucy**: The idea is that when the client first identifies with the server, it sends a magic number from the `Version` enum.  If the server doesn't support that version, then it will send back an error.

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

### Mlucy's Feedback
This feels very similar to me.

The main difference is that functions are represented as strings, which I have two problems with:
* It's less efficient on the wire -- "grouped_map_reduce" is several times as long as 49.
* Clients will have to maintain a list of functions anyway.  Say I write `r.branch(...)`; the client has to have defined a function branch there.  Since the clients have to maintain a list anyway, we might as well put it in the protobuf spec and have it be canonical/efficient.

    **flipchart**: I get the efficiency point (although I feel it might be a little overboard). However my point about versioning changes remains: if you add an additional Term type (which changes the TermType enum) will it result in a version number bump? 
    **mlucy**: I'm not sure yet.  I think the plan is to add new Term types in batches rather than incrementally so that people who write clients don't have to update them every week.

(Also, on a naming-things level, I would prefer "Term" or "Operator" over "Function" because "Function" to me implies a set of rules (e.g. that all its arguments are evaluated) that we don't necessarily follow (e.g. with `all` or `any`).

**flipchart**: Perhaps instead of "Term" you might consider "Expression". "Term" makes me think in the mathematical sense (where terms are numbers separated by addition and subtraction operations). 
**mlucy**: Hm, you're right, that might be a better word.  It might also confuse people who come from languages where Expressions and Statements are different things, though.

Just on the rules of evaluation: Does it matter? When querying without side effects, it shouldn't matter if the expressions are evaluated or not. However, either way (either function or Term) there should be documented rules around what is executed to avoid surprises, especially when there are side effects involved.

**mlucy**: It matters for efficiency reasons.  If one of the terms of the `all` is a big grouped map reduce job, you want to be sure you don't waste unnecessary time on it.

---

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

**mlucy**: We've talked a little internally about dropping protobufs entirely (the main alternative we discussed was JSON).  We eventually decided not to just because it's efficient on the wire and there are good protobuf libraries for most languages.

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