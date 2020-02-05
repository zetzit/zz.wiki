FAQ
---------------------------------------------------

Answers to recent questions and comments from around the internet.



#### SMT solving sounds slow, how much effect does it have on daily workflow?

indeed, smt solving has noticable impact on compile speed. The entire test suite executes in about a minute on a modern machine, but the C compiler part of that is merely 20 seconds, so expect an impact of **roughly 3 times as slow as C**  which is about the same impact as rust or C++. 


### what does "formally provable" really mean?

this is intentionally left vague for now. ZZ is super new, and this will gain meaning as it becomes mature.
One thing it means is that it can formally verify the C code is free of "undefined behavior". Of course having only "defined behavior" doesn't mean the program does anything useful. This is why the extremely powerful where/model expressions come into play, allowing you to specify high level proofs of actual functionality. 

### how does this compare to X

The only similar thing to ZZ is F*






