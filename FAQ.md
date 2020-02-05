FAQ
---------------------------------------------------

Answers to recent questions and comments from around the internet.



#### SMT solving sounds slow, how much effect does it have on daily workflow?

indeed, smt solving has noticable impact on compile speed. The entire test suite executes in about a minute on a modern machine, but the C compiler part of that is merely 20 seconds, so expect an impact of **roughly 3 times as slow as C**  which is about the same impact as rust or C++. 


#### what does "formally provable" really mean?

this is intentionally left vague for now. ZZ is super new, and this will gain meaning as it becomes mature.
One thing it means is that it can formally verify the C code is free of "undefined behavior". Of course having only "defined behavior" doesn't mean the program does anything useful. This is why the extremely powerful where/model expressions come into play, allowing you to specify high level proofs of actual functionality. 

Here's a high level example with type states: https://github.com/aep/zz/blob/master/examples/taint/src/main.zz 

#### how does this compare to X

ZZ draws lots of inspiration from lots of things, especially rust, but does not intend to be a competitor.
Really the only similar thing to ZZ in terms of features is F*, which is both more mature and more weird.

#### why no heap?

heap modelling will eventually be implemented. It is simply not a priority right now because currently the biggest user of ZZ is devguard, which works with microcontrollers.

#### why is the ZZ compiler not written in ZZ?

honestly rust is a pretty good language for desktop cli tools. Maybe some day zz will be self-hosted when it becomes more mature.

#### the proofs are complicated and other languages do it more elegantly 

Some languages take away the responsibility from the programmer by adding runtime checks. ZZ does not. 
You will still have to think about buffer overflows, but ZZ makes sure you did in fact think about them by forcing you to write a proof. This is more work, but significantly less work than something like coq, because zz can autogenerate a large amount of proofs from the instruction code.







