# Future Work

+ Builtin Types - probably just Int & String.
+ Function Parameters - Allow passing string and integer literals. No variables. Printf(...) would be good at this stage but might be complicated.
+ Expressions & Type Checking - Define operators for int & string (+,-,/,*,(,) for Int & concatenation for String - concatenation for string implies malloc()!)
+ Variables - Stack-allocated variables as part of a function call. Initially just Int & String
+ Returns - This implies heap-based storage for anything other than Ints.
+ User Defined Types - probably just allocate and never collect initially?
+ Malloc/Free - Do we implement free() or just skip straight to simple STW?
+ Simple STW GC - basic garbage collection algo.