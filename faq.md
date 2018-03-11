## Haskell_ML FAQ

1. [Why another Haskell machine learning library?](#why-another-haskell-machine-learning-library)

1. [Why Conal's *AD* library, rather than Ed's?](#why-conals-ad-library-rather-than-eds)

1. [Where is this project headed?](#where-is-this-project-headed)

1. [How stable is this software?](#how-stable-is-this-software)

1. [How can I get involved?](#how-can-i-get-involved)

### Why another Haskell machine learning library?

Before starting this project I researched what was already available, looking for something that would help me avoid having to start from scratch. For one reason or another, none of the preexisting libraries were quite what I needed. What follows are my original notes on my reasons for rejecting each, listed in order of fit to my needs from best to worst:

1. [grenade](https://github.com/HuwCampbell/grenade)
    This library is most promissing, being based on Justin Le's work, which I just finished reading and which I used to take a first cut.
    In fact, I may want to become more familiar with this library and consider making use of it, before I write anything else from scratch.
    Note, however, these disadvantages:

    - The library is fairly large and, compared to my simple one file alternative (_FCN.hs_), may be intimidating.
    And the goal is to set up a comfortable "first step" for people to experiment with a Haskell alternative to Python for machine learning.

    - It looks like the network type is intended to be fully specified, and redundantly so, in the client code.
    For instance, here is an example offered, in the *ReadMe*:

    ```haskell
    type MNIST
      = Network
        '[ Convolution 1 10 5 5 1 1, Pooling 2 2 2 2, Relu
         , Convolution 10 16 5 5 1 1, Pooling 2 2 2 2, FlattenLayer, Relu
         , FullyConnected 256 80, Logit, FullyConnected 80 10, Logit]
        '[ 'D2 28 28, 'D3 24 24 10, 'D3 12 12 10, 'D3 12 12 10
         , 'D3 8 8 16, 'D3 4 4 16, 'D1 256, 'D1 256
         , 'D1 80, 'D1 80, 'D1 10, 'D1 10]

    randomMnist :: MonadRandom m => m MNIST
    randomMnist = randomNetwork
    ```

    This approach precludes the _existentially hidden types_ trick offered by Justin as a way to allow:

    - run time hidden structure determination, and
    - structure agnostic serialization, for storage/retrieval of trained networks.

    I would, probably, end up having to supply a "shim" module, anyway, in order to gain back these two lost features.
    And, since my _FCN.hs_ is complete at this point anyway, I may as well just use it, perhaps taking the iris input data processing code from the _neural_ package (See below.)

1. [neural](https://hackage.haskell.org/package/neural)  
    This library has the following disadvantages:

    - It relies on the _pipes_ package, which means it involves side effects and makes equational reasoning difficult.
    - I've tried several times to engage the author, to no avail. So, I have concerns about his level of committment to support this package. (The last update to the Git repository was August 7, 2017.)

    However, it does include an example specific to the _Iris Classification_ problem, which I've chosen as the context for my first cut.
    So, it may be of some use, if only for parsing the input data.

1. [Get a Brain](https://crypto.stanford.edu/~blynn/haskell/brain.html)
    This blog post just offers some Haskell code for doing machine learning type things. Its disadvantages include:

    - No Git repository to fork from, or act as a central hub for discussion, issue tracking, collaborations, etc.
    - Its focus is on the _MNIST_ data set, which is more complicated than what I want, as a first cut.
    - The code is written in a rather adhoc-ish manner. I suspect the _grenade_ code will make a much better starting point, given its type richness and use of dependent type techniques, ala Justin Le.

1. [Fully Connected Neural Network Algorithms](http://andrew.gibiansky.com/blog/machine-learning/fully-connected-neural-networks/)
    This blog post offers no actual code. However, I should mention it in my report, as a general reference, because it goes into a fair amount of detail about an alternative to calculating the Hessian matrix, for including second order differentials in the training algorithm.

1. [Naive Convolution in Haskell](https://www.blaenkdenum.com/posts/naive-convolution-in-haskell/)
    This blog post isn't specific to machine learning.
    However, it is of interest, due to its in-depth treatise of optimizing convolution in Haskell.

### Why Conal's *AD* library, rather than Ed's?

Many of you reading this FAQ are no doubt familiar with [Ed Kmett's automatic differentiation library](https://hackage.haskell.org/package/ad), a wonderfully rich platform upon which to construct such things as machine learning libraries.
So, then, why didn't I choose to use Ed's library?
Certainly, not because Ed's library isn't an excellent solution for doing automatic differentiation.
It is. However, Conal's is expressed using a *purely categorical vocabulary* and implemented using his [categorical compilation plugin for GHC](https://github.com/conal/concat). And this approach yields several advantages:

1. We're able to build up new objective functions using standard Haskell types, as opposed to just those types available through some library API. And, because of the simple and correct-by-construction (calculated) implementation, we're left with a large degree of confidence that our new function has been differentiated correctly, despite its complexity.
(See [Conal's paper](http://conal.net/papers/essence-of-ad/).)

1. We're able to target different implementations (i.e. - CPU, GPU, FPGA, etc.) with no change to the source code, thanks to Conal's categorical compilation GHC plugin. This ability allows us to employ new forms of coprocessing/acceleration (some of which may be highly parallel in nature) with very little (if any) impact to our originally captured design intent.

### Where is this project headed?

The answer to the previous question gives a hint: we're looking towards targeting various forms of hardware coprocessing/acceleration methodologies, using the same source code for all. We'll achieve this goal simply by targeting a different category when compiling.
Taking this approach the next obvious step, one can imagine implementing automatic design partitioning between CPU and either a GPU or FPGA based coprocessor, wherein several different partitioning boundaries can be tried without having to change the source code!

### How stable is this software?

Both this library and the *ConCat* library upon which it depends are still very experimental.
Indeed, the GHC plugin that makes categorical compilation possible often breaks when presented with new and before untried coding styles.
However, we believe that the benefits of categorical compilation make enduring the adolescent phase of the plugin well worthwhile and hope that you agree.

### How can I get involved?

Clone this repository (and, perhaps, `conal/concat`, as well), start poking around, and contact us with your questions, comments, ideas, rants, pull requests, etc.
We’re sharing this work openly as a contribution to the community _and_ because we welcome your involvement!