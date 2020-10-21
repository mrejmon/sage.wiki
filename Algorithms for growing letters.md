*l* = the letter whose unboundness we are checking

*m* = the morphism with which *l* creates D0L system

*n* = number of rewriting rules in the morphism

*L* = sum of the lengths of all right-hand sides in the rewriting rules in the morphism

## algorithms:

### Sagemath

V dokumentaci je odkaz na 4. kapitolu v téhle [knížce](pdf/combinatorics_automata_and_number_theory.pdf), ve které je sice opravdu neuvěřitelné množství informací, ale přijde mi, že tenhle algoritmus tam popsaný není (ctrl+f "cyclotomic" == 0).

Incidenční matice (dále IM): *n* x *n* matice, kde na pozici (*i*, *j*) (řádek, sloupec) je četnost *i*-tého písmena v pravé straně přepisovacího pravidla *j*-tého písmena.

![](img/grow1_colors.png)

Zelená: Morfismus je primitivní, když IM je primitivní, což je když pro nějaké *k* je IM^*k* pozitivní -> po *k* krocích se z každého písmena vygenerují všechna písmena, po dalších *k* krocích se to stane znova -> všechna písmena budou growing.

Modrá: Jenom mění písmena na jejich indexy v abecedě.

Fialová: Popis funkce je "Returns the subspace on which the incidence matrix of self acts by roots of unity.", což netuším co znamená. Implementace má něco do činění s charakteristickým polynomem a "cyclotomic" polynomy (TODO). Co jsem tak ale vypozoroval, tak podle mě vrací podprostor, kde se nachází vektory bounded slov, které pohoří na pravidlech typu 'x->x' a 'y->z, z->y'. To potvrzují i ty examples v kódu:
```
  sage: WordMorphism('0->1,1->0').abelian_rotation_subspace()
  Vector space of degree 2 and dimension 2 over Rational Field
  Basis matrix:
  [1 0]
  [0 1]
  sage: WordMorphism('0->01,1->10').abelian_rotation_subspace()
  Vector space of degree 2 and dimension 0 over Rational Field
  Basis matrix:
  []
  sage: WordMorphism('0->01,1->1').abelian_rotation_subspace()
  Vector space of degree 2 and dimension 1 over Rational Field
  Basis matrix:
  [0 1]
  sage: WordMorphism('1->122,2->211').abelian_rotation_subspace()
  Vector space of degree 2 and dimension 1 over Rational Field
  Basis matrix:
  [ 1 -1]
  sage: WordMorphism('0->1,1->102,2->3,3->4,4->2').abelian_rotation_subspace()
  Vector space of degree 5 and dimension 3 over Rational Field
  Basis matrix:
  [0 0 1 0 0]
  [0 0 0 1 0]
  [0 0 0 0 1]
```
Ten čtvrtý příklad je zajímavý, vrací podprostor, kde se nachází vektory, které nepředstavují žádná slova (počet písmen musí být >=0), a zároveň vrací něco, i když ani jedno písmeno není bounded. Dále má funkce "problémy" s pravidly typu: 'x->', 'y->z,z->', 'y->z,z->z' apod.
```
sage: WordMorphism('a->',codomain=Words('a')).abelian_rotation_subspace()
Vector space of degree 1 and dimension 0 over Rational Field
Basis matrix:
[]
sage: WordMorphism('a->b,b->',codomain=Words('ab')).abelian_rotation_subspace()
Vector space of degree 2 and dimension 0 over Rational Field
Basis matrix:
[]
sage: WordMorphism('a->ab,b->',codomain=Words('ab')).abelian_rotation_subspace()
Vector space of degree 2 and dimension 1 over Rational Field
Basis matrix:
[1 1]
sage: WordMorphism('a->b,b->b',codomain=Words('ab')).abelian_rotation_subspace()
Vector space of degree 2 and dimension 1 over Rational Field
Basis matrix:
[0 1]
```

Oranžová: right_kernel() vrací podprostor vektorů, které potom, co vynásobí matici zprava, jsou nulové. Podle mě se tím tedy nachází podprostor, kde se nachází vektory bounded slov, které pohoří na pravidlech typu 'x->', a také se pomocí toho nachází písmena, která po <="last_coef" substitucích mají stejný obsah (tím se vyřeší 'y->z,z->problém' etc.) (+ poznámka: ...M(M(Mv)) = M^(k)v).
```
sage: m = WordMorphism('a->b,b->c,c->c',codomain=Words('abc'))
sage: m.incidence_matrix().charpoly().coefficients(sparse=False)
[0, 0, -1, 1] => last_coef = 2
sage: m.incidence_matrix()
[0 0 0]
[1 0 0]
[0 1 1]
sage: m.incidence_matrix()**1
[0 0 0]
[1 0 0]
[0 1 1]
sage: m.incidence_matrix()**2
[0 0 0]
[0 0 0]
[1 1 1]
sage: (m.incidence_matrix()**2).right_kernel()
Free module of degree 3 and rank 2 over Integer Ring
Echelon basis matrix:
[ 1  0 -1]
[ 0  1 -1]
```
Z nějakého důvodu (TODO) ten last_coef nám řekne, kolik musíme udělat mocnin, abychom odhalili všechna ta stejná písmena. To change_ring() je tam pak jenom proto, aby to šlo sečíst s výsledkem fialové.

Žlutá: Pak už se jenom podíváme, zda vektory představující jednotlivá písmena se nachází v tom podprostoru vzniklým součtem těch dvou nalezených. Tady se ty vektory písmen najdou sofistikovaně tak, že si vezmeme báze prostoru, jímž je ten podprostor podprostorem.

Časová složitost: Vytvoření incidenční matice určitě *O(n^2 + L)*. Určitě taky musíme najít charakterizační polynom, což je zdá se něco mezi *O(n^2)* a *O(n^3)*.
[[1](http://www.cecm.sfu.ca/personal/pborwein/MITACS/papers/PernetArne.pdf)]
[[2](https://hal.archives-ouvertes.fr/hal-00004056v2/document)]
[[3](https://ljk.imag.fr/membres/Clement.Pernet/Publications/issac07_pernet.pdf)]
Další analýza TODO.

### "Intuitive"
#### Idea:
If we apply *m* to *l* *n*-times, and save all the intermediate results (like this):
```
def is_growing(m, l):
  Q = l
  S = []
  for _ in range(n):
    S.append(Q)
    Q = m(Q)
  if Q == '': return false
  # ???
```
then it seems, that there are only two possibilities: either some element of *S* is equal to *Q*, which means *l* is not growing (this case is obvious, if it repeated once, it will repeat again and again), OR some element of *S* is a subsequence of *Q*, which seems to imply *l* is growing (this case needs some proving, along with the part of there not being any other possibilities TODO). The idea is that *n* applications is enough to uncover all the "traps" that can shroud the fact whether *l* is growing.

This would mean we can replace ??? in the above function with something like:
```
return not any(elem == Q for elem in S)
```

Only finds unboundness for a single letter of the alphabet.
#### Examples:

(from Sagemath docs)

1) *m*: {0 -> 01, 1 -> 1}, *l*: 0 => *S*: (0, 01), *Q*: 001 => 0 is a subsequence of *Q* => unbounded

2) *m*: same, *l*: 1 => *S*: (1, 1) *Q*: 1 => 1 is equal to *Q* => bounded

3) *m*: {0 -> 01, 1 -> ''}, *l*: 0 => *S*: (0, 01), *Q*: 01 => 01 is equal to *Q* => bounded 

4) *m*: {0 -> 01, 1 -> 10}, *l*: 0 => *S*: (0, 01) *Q*: 0110 => 0 is a subsequence of *Q* => unbounded (similar for *l*: 1)

5) *m*: {0 -> 1, 1 -> 2, 2 -> 01}, *l*: 0 => *S*: (0, 1, 2), *Q*: 01 => 0 is a subsequence of *Q* => unbounded

6) same, *l*: 1 => *S*: (1, 2, 01), *Q*: 12 => 1 is a subsequence of *Q* => unbounded

7) same, *l*: 2 => *S*: (2, 01, 12), *Q*: 201 => 2 is a subsequence of *Q* => unbounded

8) *m*: {a -> bc, b -> bcc, c -> ''}, *l*: a => *S*: (a, bc, bcc), *Q*: bcc => bcc is equal to *Q* => bounded

These example are from Sagemath docs, so they were not made specifically to attack/illustrate this algorithm, but even on other examples I could not come up with anything which would invalidate the algorithm. Here is at least one example to show a subsequence instead of a factor is necessary:

*m*: {0 -> 11, 1 -> 22, 2 -> 12}, *l*: 0 => *S*: (0, 11, 2222), *Q*: 121212 => 11 is a subsequence but not a factor of Q => unbounded

Now, the time complexity of applying the morphism *n* times is in the really worst case O(*L^n*) (for *m*: {0 -> 00}). However, since we are looking for a subsequence, we only need the number of letters, not the order between them. Therefore we can create the incidence matrix (*O(n^2 + L)*), one-hot encode *l* as a vector, multiply it *n* times with the incidence matrix (*O(n^3)*) and then find equal vectors (or vectors representing subsequences) (*O(n^2)*), which brings us to a total time complexity of *O(n^3 + L)*.

### Substitution / graph

The only rewriting rules that can cause boundedness are the ones where the right-hand side has length <= 1, so it seems we could get a simple algorithm by "substituting" all these problem rules into the remaining rules. Of course, this might cause some of the remaining rules to become problem rules themselves etc. Another problem is that rules of the 'x -> x' variety are quite problematic to substitute (this is solved by adding a special letter *t* to the alphabet, which represents such "terminal" letters).

The (asymptotically) fastest way I have found to implement such an algorithm is by representing the morphism by a graph - each letter of the alphabet is transformed into a vertex, and there is a directed edge from one vertex to another if the other vertex (its letter) is present in the first ones rewriting rule, with weight equal to how many times it is there (which means the order of letters is forgone again). As the rules are "desubstituted", theirs corresponding vertices are removed.

Example morphism -> graph transformation:

a -> bc, b -> bcc, c -> ''

![](img/grow3_intro.png)

At the beginning all the vertices are put into a queue. When a vertex is popped, it is checked if its corresponding rewriting rule is a problem one (more on this below). If it isn't, nothing is done. However, if it is, then the vertex is removed from the graph, any edges from parent vertices are modified accordingly (also more on this below) and the parents themselves are put into the queue, if they are not already in it and also if they were not previously removed from the graph. After the queue is empty, all the vertices which remain in the graph are unbounded and the removed ones are bounded (with an exception, again more on this below)

Queue is used since it (intuitively) seems to me like the algorithm would finish with it faster than with a stack.

The letters in the alphabet are WLOG rewritten as 0, 1 .. n-1, so that they can be used for indexing a vector.

For each vertex we have: 
  * removed: bool, if it's or isn't removed (default is False)
  * inq: bool, if it's or isn't currently in queue (default is True)
  * edges: vector of n + 1 integers, where positive numbers represent outgoing edges and their weights (+1 to make a place for *t*)
  * edge_cnt: integer, number of outgoing edges
  * edge_weight1_cnt: integer, number of outgoing edges with weight 1
  * parents: unsorted list of indices of the parent vertices (this is the only thing *t* also needs)
  
Furthermore, we also have *possibly*, a list of removed vertices which still might be unbounded, empty at first.
  
*edges* (aka an adjacency matrix) takes *O(n^2)* memory, *parents* *O(n+|E|)=O(n+L)*, the rest *O(n)*. It takes us *O(L)* time to read the right-hand sides of the morphism, in total *O(n^2 + L)* time. Code for this is skipped here, since it is not interesting. Code for the rest of the algorithm is here (vertex with index *n* represents *t*, a special vertex/letter to which letters with rules of the 'x->x' variety are substituted):
```
from collections import deque

q = deque(maxlen=n)
for i in range(n):
  q.append(i)
  
while not q.empty():
  i = q.popleft()
  inq[i] = False
  
  # case 1
  if edge_cnt[i] == 0: 
    removed[i] = True
    add_parents_to_queue_if_possible(i)
    go_through_parents_and_remove_their_outgoing_edge_to_this_vertex(i)
    
  elif edge_cnt[i] == 1:
  
    # case 2
    if edges[i][n] != 0: 
      removed[i] = True
      add_parents_to_queue_if_possible(i)
      go_through_parents_and_move_their_outgoing_edge_to_this_vertex(i, n)
  
    elif edge_weight1_cnt[i] == 1:
    
      # case 3
      if edges[i][i] != 0:
        removed[i] = True
        add_parents_to_queue_if_possible(i)
        go_through_parents_and_move_their_outgoing_edge_to_this_vertex(i, n)
        
      # case 4
      elif:
        possibly.append(i)
        j = find_only_child(i)
        removed[i] = True
        add_parents_to_queue_if_possible(i)
        go_through_parents_and_move_their_outgoing_edge_to_this_vertex(i, j)
      
for i in possibly:
  if edge_cnt[i] == 1 and edged[i][n] == 0:
    removed[i] = False
    
return removed
```

Helper functions:

```
def add_parents_to_queue_if_possible(i):
  for k in parents[i]:
    # Without either of these checks removed vertices could be inspected again,
    # which shouldn't break the algorithm or anything, but could raise asymptotic
    # complexity due to find_only_child being called more than constant amount of times
    # per vertex (go_through_parents... is fine since removed vertices have no parents).
    if not inq[k] and not removed[k]:
      q.append(k)
      
def go_through_parents_and_remove_their_outgoing_edge_to_this_vertex(i):
  for k in parents[i]:
    if edges[k][i] == 1:
      edge_weight1_cnt[k] -= 1
    edge_cnt[k] -= 1
    edges[k][i] = 0

def find_only_child(i):
  for j in range(n+1):
    if edges[i][j] != 0:
      return j

def go_through_parents_and_move_their_outgoing_edge_to_this_vertex(i, j):
  for k in parents[i]:
    from = edges[k][i]
    to = edges[k][j]
    
    edges[k][j] = edges[k][i] 
    edges[k][i] = 0
    
    if from == 1:
      if to == 0:
        parents[j].append(k)
      elif to == 1:
        edge_cnt[k] -= 1
        edge_weight1_cnt[k] -= 2
      elif:
        edge_cnt[k] -= 1
        edge_weight1_cnt[k] -= 1
    elif:
      if to == 0:
        parents[j].append(k)
      elif to == 1:
        edge_cnt[k] -= 1
        edge_weight1_cnt[k] -= 1
      elif:
        edge_cnt[k] -= 1
    
    if edges[k][i] == 1:
      edge_weight1_cnt[k] -= 1
    edge_cnt[k] -= 1
    edges[k][i] = 0
  
  parents[i] = []
```

Visual explanation of the cases of problem rules:

![](img/grow3_cases.png)

About case 2 and *possibly*: Vertices with rules of the type 'x -> y', y != x are an exceptional case. They are removed from the graph, so that they are not readded into the queue (important for time complexity analysis), but their outgoing edge might still be redirected or even removed when other vertices are removed (it is not possible for them to gain new edges though, outgoing or ingoing). More importantly, if at the end of the algorithm they still have an outgoing edge, and it is NOT going to *t*, they are also unbounded! Which is what the last loop in the code above checks. It is also not possible for their outgoing edge to go to another vertex also in *possibly*, since this edge would have been redirected when the other vertex was removed.

Time complexity: We start with *n* vertices in the queue. When a vertex is popped, either nothing (constant) is done, or if it is removed from the graph, at most *n* vertices are added to the queue (all cases) and at most *n* vertices are searched to find a child vertex (only case 4). However, each vertex is removed at most once from the graph! This means in the worst case each vertex is popped *n* times from the queue, and *(n-1)* times constant amount of work is done and once linear amount of work is done => *n \* ((n-1)\*1 + 1\*n) = O(n^2)*. When combined with the time needed to read input and to create required data structures, total time complexity becomes *O(n^2 + L)*.

Memory complexity: *O(n^2 + L)* as described above.

Addendum: This morphism simplification (or a simpler version) could perhaps also be used for other problems, e.g. checking mortality of a word, satisfaction of the edge condition for a letter or others.
