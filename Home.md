## word morphism

### is injective

The problem of checking whether a word morphism is injective is equal to the problem of checking whether a code is uniquely decodable.

From Combinatorial Algorithms on Words (1984):

[[img/unique_decodability_open_problem.png]]

introduction [[wikipedia](https://en.wikipedia.org/wiki/Sardinas%E2%80%93Patterson_algorithm)]

nL algorithm [[Rodeh 1982 (pdf article)](pdf/rodeh1982.pdf)]

another nL algorithm [[Apostolico 1984 (pdf article)](pdf/apostolico1984.pdf)]

another nL algorithm + log(n)L algorithm for a special case [[Hoffman 1984 (pdf article)](pdf/hoffman1984.pdf)]

This 1995 [[article](https://ieeexplore.ieee.org/document/370097)] lists the algorithms above as the asymptotically best ones known, probably still true in 2020. This [[article](https://www.researchgate.net/publication/267113950_A_novel_test_for_unique_decipherability_of_codes)] from 2011 looks slightly promising, but only the abstract is available.

### is unboundedly repetitive & is pushy

[Starosta 2015 (article)](https://www.sciencedirect.com/science/article/pii/S1570866715000490)

## finite word

### rational exponent

Rational exponent is simply equal to the length of the word divided by the minimal period of the word.

Minimal period can be computed with the length of the word minus the longest border of the word, which can be computed with the classical algorithm (failure function of the Knuth-Morris-Pratt string matching algorithm) in linear time and space [[random website](https://cp-algorithms.com/string/prefix-function.html#toc-tgt-5)].

Linear time constant space algorithm for finding the minimal period [[Crochemere 1994 (pdf textbook)](http://www-igm.univ-mlv.fr/~mac/REC/text-algorithms.pdf#page=345)][[context on stack overflow](https://stackoverflow.com/a/53398311)].

## languages

Adding languages seems to depend upon an old unfinished ticket [[link1](https://trac.sagemath.org/ticket/12224)][[link2](https://wiki.sagemath.org/LanguagesAndTilings)].