## is word morphism injective

The problem of checking whether a word morphism is injective is equal to the problem of checking whether a code is uniquely decodable.

From Combinatorial Algorithms on Words (1984):

![](img/unique_decodability_open_problem.png)

Links:

introduction [[wikipedia](https://en.wikipedia.org/wiki/Sardinas%E2%80%93Patterson_algorithm)]

nL algorithm [[Rodeh 1982 (pdf article)](pdf/rodeh1982.pdf)]

another nL algorithm [[Apostolico 1984 (pdf article)](pdf/apostolico1984.pdf)]

another nL algorithm + log(n)L algorithm for a special case [[Hoffman 1984 (pdf article)](pdf/hoffman1984.pdf)]

I have implemented an asymptotically slower (L^2) but easier to code algorithm in [this branch](https://github.com/mrejmon/sage/compare/develop...is_injective). It was taken from the second section in the article by Rodeh.

This 1995 [[article](https://ieeexplore.ieee.org/document/370097)] lists the algorithms above as the asymptotically best ones known, probably still true in 2020. This [[article](https://www.researchgate.net/publication/267113950_A_novel_test_for_unique_decipherability_of_codes)] from 2011 looks slightly promising, but only the abstract is available.

Sagemath: Not implemented.

## rational exponent of a finite word

Rational exponent is simply equal to the length of the word divided by the minimal period of the word.

Minimal period can be computed with the length of the word minus the longest border of the word, which can be computed with the classical algorithm (failure function of the Knuth-Morris-Pratt string matching algorithm) in linear time and space [[random website](https://cp-algorithms.com/string/prefix-function.html#toc-tgt-5)].

Theoretically could be improved with a linear time constant space algorithm, like this one [[Crochemere 1994 (pdf textbook)](http://www-igm.univ-mlv.fr/~mac/REC/text-algorithms.pdf#page=345)][[context on stack overflow](https://stackoverflow.com/a/53398311)] (finds the minimal period), but might be slower in practice?

Sagemath:

[length_border](https://github.com/sagemath/sage/blob/dbd108c10b34ba528eb3a6121dc0762892b4ee02/src/sage/combinat/words/finite_word.py#L3338): Uses the classical algorithm from two paragraphs above. Ok.

[minimal period](https://github.com/sagemath/sage/blob/dbd108c10b34ba528eb3a6121dc0762892b4ee02/src/sage/combinat/words/finite_word.py#L3380): Is computed like this: length - length_border. Ok.

[rational exponent](https://github.com/sagemath/sage/blob/dbd108c10b34ba528eb3a6121dc0762892b4ee02/src/sage/combinat/words/finite_word.py#L3412): Is computed like this: length / minimal_period. Ok.

[integer exponent](https://github.com/sagemath/sage/blob/dbd108c10b34ba528eb3a6121dc0762892b4ee02/src/sage/combinat/words/finite_word.py#L3581)
 (called order): Is computed like this: length / primitive_length. Primitive length (where by primitive is meant the primitive root of the word) is computed like this:
```
        l = lu = self.length()
        if l == 0:
            return 0
        p = self.prefix_function_table()
        while l > 0:
            l = p[l-1]
            if lu % (lu - l) == 0:
                return lu - l
```
I cannot come up with an example of a word, where we couldn't just use an IF instead of the WHILE, like so:
```
        l = self.length()
        if len == 0:
            return 0
        per = self.minimal_period()
        if l % per == 0:
            return per
        else:
            return l
```

But it does not really matter, as the algorithm still takes linear time (due to the border calculation) and in practice the slowdown is probably negligible.

## languages

Adding languages seems to depend upon an old unfinished ticket [[link1](https://trac.sagemath.org/ticket/12224)][[link2](https://wiki.sagemath.org/LanguagesAndTilings)].

## is word morphism "injective on language"

We are interested whether a word morphism is injective on a narrower set of words, more specifically on the S(L(G)) of some D0L system G (see below). If the morphism is injective in the general case, it will be also injective in the narrower case, same cannot be said for non-injectivity though (conversely the other way). It is not trivial to figure out how to efficiently adapt the previous algorithm. It can be done by combining it with a has_factor_in_language method, but maybe a more efficient way is possible. Nonetheless I have implemented an almost brute force solution for the has_factor_in_language method in [this branch](https://github.com/mrejmon/sage/compare/develop...has_factor_in_language) (with non-trivial time complexity calculation).

Sagemath: Not implemented.

See circularity below.

## D0L system

From [Rozenberg & Salomaa 1976](pdf/rozenberg1976.pdf).

*D0L system* is an instance of a language system. The main differences between language systems and formal grammars are that the rules are applied parallelly, not sequentially, and that there is no distinction between terminals and non-terminals (except for extended language systems).

D0L system consists of an alphabet, rewriting rules / morphism with domain and codomain from that alphabet and a starting word from that alphabet (axiom). L means language, 0 means without interactions/context (left sides of the rewriting rules consist of a single letter), D means deterministic (for each letter there is only one rule).

Usually the things that interest us are the languages created by these systems. If G is a D0L system, L(G) is the language created by repeatedly applying the morphism to the axiom, and S(L(G)) is the language of factors of the previous language.

There is no class in Sagemath representing D0L systems (possibly Word Morphism with an axiom as an argument is enough).

Interesting aspect of the D0L systems are the *growth functions* (Chapter 7 of above), which are functions, that return the size of the n-th word created by applying the morphism n-times to the axiom. Therefore only the length of the words is important and the content is totally disregarded. It turns out that the growth functions are always bounded from above by *tu^n*, where *t* is length of the axiom and *u* is the length of the longest right-hand side, that is, they are at most exponential. Furthermore, if they are not bounded by a constant, they are at least logarithmic.

Sagemath: Not implemented.

## infinite repetitions - [Klouda & Starosta 2015](pdf/KloudaStarosta2015.pdf)

The authors prove that there is only a finite amount of infinite repetitions in a given D0L system and give an algorithm for finding them. If G is an D0L system, then *infinite repetition* is a word, for which all its powers can be found in S(L(G)). Two infinite repetitions that are the same word but "rotated" (conjugate) are considered equivalent. The algorithm is not implemented in Sagemath, and I don't think neither is anything concerning infinite repetitions.

I have found several interesting concepts while reading the article.

### simplification
Introduced in [Ehrenfeucht & Rozenberg 1978](pdf/ehrenfeucht1978.pdf).

Any non-injective morphism has a *simplification* that is injective. Injective morphisms are called *elementary* and cannot be simplified.

![](img/morphism_injective_simplification.png)

The authors have have used the concept of simplification while finding all the infinite repetitions in a morphism. Injectivity makes such a task easier and they are "allowed" to study simplifications instead since they have proven that for any infinite repetition in the non-injective morphism there is a corresponding infinite repetition in its simplification.

Algorithm: First use a Proposition 3.6 from [Kobayashi & Otto 2000](pdf/kobayashi2000.pdf) to go from a erasing morphism to a non-erasing one (didn't look into it much but seems easy) and then adapt the algorithm from [Harju & Karhumäki 1986](pdf/harju1986.pdf) to go from a non-erasing morphism to an injective one (need to look into it more but the paper looks non-trivial) (TODO).

Sagemath: Not implemented.

### bounded letters

A letter is *bounded* if when it is used as an axiom the language it generates is finite, otherwise it is *unbounded* or *growing*. The bounded subset of the alphabet is usually signified by a zero subscript.

Sagemath: Implemented [here](https://github.com/sagemath/sage/blob/5ec24db1818244b36e6e97ba72d24e06a0db4ed0/src/sage/combinat/words/morphism.py#L3017). The implementation and its complexity seem non-trivial. There is a reference to [a chapter from a book](pdf/factor-complexity.pdf), but it is possible it only concerns itself with the theory behind bounded letters and not with the algorithm for deciding them (TODO).

Bounded letters were introduced in the article since infinite repetition made from only bounded letters are easy to find (or at least easier than the ones containing at least one unbounded letter).

### is pushy & graph of unbounded letters

A D0L system G is *pushy* if S(L(G)) contains an infinite amount of words made up of only bounded letters. If there is an infinite repetition made up of only bounded letters, then it is easy to see that G is pushy. From the article it seems the other way is also correct (Theorem 12) (perhaps similar to repetitiveness and strong-repetitivenesss).

Authors reintroduce the *edge condition* by [Euhrenfeucht & Rozenberg 1983](pdf/euhrenfeucht1983.pdf), which says that a D0L system is pushy iff there exist: 

![](img/edge_condition.png)

Then they expand upon it with a notion of a graph of unbounded letters:

![](img/graph_of_unbounded_letters.png)

Only unbounded letters are used for vertices since I guess bounded ones cannot satisfy the edge condition, otherwise they wouldn't be bounded?

The authors use it to find the infinite repetitions made from only bounded letters, but it also seems as a slightly easier way for checking pushiness. Maybe it could also be used to check if a word from only bounded letters belongs to S(L(G)).

As the D0L system is deterministic (only one rule for each letter), and the letters are unbounded (right side cannot be empty) there is 1 outgoing edge from each vertex, creating the so-called [functional graphs](https://en.wikipedia.org/wiki/Pseudoforest#Graphs_of_functions), which seem to have exactly one cycle in each weakly connected component.

Word (or a letter) is *mortal*, if it can be derived into the empty word after an unspecified amount of morphing, otherwise it is *immortal*. All words are immortal if the morphism is non-erasing. 

All in all, it seems easy to check that a bounded letter is bounded, that a mortal label is mortal, that a letter satisfying edge condition satisfies edge condition, but slightly non-trivial to check that an ubounded letter is unbounded etc, due to not knowing when to end the search (TODO).

Sagemath: Not implemented.

### fixed point

*Fixed point* is an infinite word, that is the same after the morphism is applied to it once. *Periodic point* is an infinite word, that is the same after the morphism is applied to it an unspecified amount of times. These points also usually seem to be created by starting with a single letter of the alphabet.

An infinite word can be *eventually periodic* (xy^w), *purely periodic* (y^w) or *aperiodic* (x). If the word is purely periodic, it is also eventually periodic. Is there something like eventually periodic but reversed (y^(w)x)?

The authors prove that there is a correspondence between (purely periodic) (periodic points) and infinite repetitions with at least one unbounded letter.

Sagemath: [fixed point](https://github.com/sagemath/sage/blob/develop/src/sage/combinat/words/morphism.py#L1800), [fixed points](https://github.com/sagemath/sage/blob/develop/src/sage/combinat/words/morphism.py#L1894), [periodic point](https://github.com/sagemath/sage/blob/develop/src/sage/combinat/words/morphism.py#L1938), [periodic points](https://github.com/sagemath/sage/blob/develop/src/sage/combinat/words/morphism.py#L1974) - algorithms TODO.

## circular & unboundedly repetitive [Klouda & Starosta 2013](pdf/KloudaStarosta2013.pdf)

Definition is actually from [this article](pdf/KloudaMedkova2015.pdf) (more succinct):
(the P in PD0L means propagating, which means non-erasing)

![](img/circularity.png)

Injective on S(L(G) means "injective on language" from above, and is also to referred to as the D0L system being injective. If the D0L system is not injective, but the definition holds, then it is *weakly circular*.

Circularity says, that a long enough factor of S(L(G)) has a single pre-image except for a constant prefix and suffix, something like a relaxed injectivity. The name apparently comes from circular codes. It is also for some reason something like the opposite of repetitiveness.

PD0L system is not weakly circular => it is repetitive (probably other way around too?).

D0L system is repetitive => it is pushy OR unboundedly repetitive.

Injective PD0L system is circular <=> it is not unboundedly repetitive.

D0L system is unboundedly repetitive if it contains an infinite repetition with a unbounded letter.

It should be possible to use the algorithm (for finding infinite repetitions) from the previous paper for finding unbounded repetitiveness / circularity (what about the injectivity requirement though?). Proposition 10 from the article also seems like an interesting way to approach the problem.

![](img/prop10.png)

Sagemath: Not implemented.
