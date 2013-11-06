## 13-11-06 @ 10:30am

* Pavel added cost modeling to help guide search
* A couple new ideas
  - introducing branches to allow for different regimes. 
    + how to generate branch expression?
  - what would we need to generate kahan summation?
    + keep it simple: new mode for functions folded over a list
    + rewrite rule to generate the body of the loop
* New/more sources of benchmarks
  - James to type up some stuff from Hamming
  - Akshay to put in some logistic regression stuff
  - Ask ML students for code?
  - Talk to Carlos/other faculty with examples?

## 13-10-30 @ 10:30am
Pavel prototype pretty sweet for our one example.

Need more diversity in synthesizer.

Guide by benchmarks drawn from:
* Examples out of our heads
    * quadratic equation
* JS code on le interwebs
    * Pavel looking at math.js
* Examples from numerical methods texts
    * [Numerical Computing with MATLAB](http://www.mathworks.com/moler/chapters.html) (available online)
    * [Numerical Methods for Scientists and Engineers](http://www.amazon.com/Numerical-Methods-Scientists-Engineers-Mathematics/dp/0486652416/ref=sr_1_1?ie=UTF8&qid=1383173013&sr=8-1)
* Talk to people at UW who actually do this stuff
    * applied math / physics

## 13-10-25 @ 9:30am
2D conceptual framework:
* (A) equiv over R vs. (B) float error reduced
* A handled by CAS, B seems harder
* prove equivalence over the reals?
* yes
    * prove error over floats reduced?
    * yes
        * does no harm
        * most demanding case
        * probably produce slowest code
        * for critical software
    * no
        * more aggressive error optimization
        * result "correct" over reals... but who cares?
        * perhaps this case makes least sense?
        * how to eval?  who is this for?
* no
    * prove error over floats reduced?
    * yes
        * so non-equiv real, but better error wrt to spec for float
        * seems weird! lets us use stuff that "works" but we can't prove
            * Akshay's complex differentiation trick
            * taylor series expansion
        * still appropriate for critical software?
    * no
        * best effort
        * should produce fastest code (?)
        * how to eval?
            *why not just make every program "0.0"?

We should shoot for (Yes, Yes) -- proving equivalent over reals and proving the error is reduced, then we relax constraints to explore full space.

Need to consider "bigfloats" and continued fractions.  Why wouldn't programmer just use these?  Presumably efficiency.  Need to consider this when asking who tool is for.  How do we eval vs. these?

What about float optimizations in GCC?  Can we help there?
* historically, gcc has screwed this up with associativity
* seems harder dealing with arbitrary code from the wild
* ensure not using SSE when error is important?
* drop doubles to floats when error doesn't matter?

Example analysis:
```
  (e^x - 1)/x
vs.
  let y = e^x in (y - 1)/log(y)
```

We can generate code which depends on dynamic properties
* test for which regime this run is in
* use version of the program most robust for this run
* e.g. quadratic equation, `if(abs(a-c) < N) { QE1 } else { QE2 }`

Related work:
* Zhendon Su POPL 13
    * http://www.cs.ucdavis.edu/~su/publications/popl13.pdf
* Kahan
    * http://www.cs.berkeley.edu/~wkahan/
* gotoblas
    * http://c2.com/cgi/wiki?GotoBlas
    * http://www.tacc.utexas.edu/tacc-projects/gotoblas2/
    * http://www.openblas.net/
* atlas
    * http://math-atlas.sourceforge.net/
* fftw (?)
    * http://www.fftw.org/

### **TODO**
Prototype pattern matcher to search through equiv exprs over reals