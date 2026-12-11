---
title:  "The Axiom of Choice in Type Theory" 
date:   2022-11-25 13:14:21 +0000
permalink: /posts/2022/11/Axiom-Choice/
tags:
  - set theory
  - foundations 
---


Assume you have an infinite collection of non-empty sets $$\mathcal{A}$$

$$
\mathcal{A} = A_0, A_1, A_2, \dots, 
$$

We would like to _choose_ an element from each of these sets and put then into a new set $$B$$.

What it seems to be an easy problem to solve is in fact not something we can do
within Zermelo-Fraenkel set theory (ZF) without the so-called _axiom of choice_
(AC) which postulates the existence of such as set. 

What sometimes you may hear is that "the existential quantifier gives you an
element satisfying the predicate but does not really tell you what element that
is". This is, in my opinion, a misleading sentence describing a somewhat secondary problem with with choice
and leading the audience to think that choice is somehow connected with intuitionism/constructivism. 

Consider the existential predicate 

$$
\exists x. P(x).
$$

The excluded third (or excluded middle) $$P \vee \neg P$$ is only one of the
axioms that would allow one to prove the statement without exhibiting a witness.
Generally speaking, there are many axioms that would allow one to prove the
statement without the need of providing any witness at all.

This, however, does not affect our ability --- once the statement is proved ---
of extracting  an object $$a$$ such that $$P(a)$$.


The problem of constructing a choice set is more connected with *infinity*. In general, if the collection of sets is infinite  

> we would need to apply an infinite amount of existential eliminations to collect the elements for each set

however, but proofs ought to be finite objects.

This would not be a problem if we knew that the existential chose a unique
element out of each set. In other words, if each set had some kind of structure,
like a _well-ordering_ that would allow us to single out one unique element out
of the set then we would be able to define the set of all of these elements.
The problem is: 

> in general, sets do not allow us to single out a specific element.

And this is what the sentence I mentioned at the beginning may refer to.  So
there are two issues here: one has to do with *infinity* the other has to do
with *uniqueness*.

The argument that I will make at the end is that in a constructive type theory
both *infinity* and *uniqueness* are built-in, but simply because we define
predicates as functions!. 

### Finite Choice
With finite collections of sets there is no issue. 
Consider one non-empty set $$A$$. Formally $$A \neq \emptyset$$,
then by definition $$\exists x. x \in A$$.  Using existential elimination, we
can introduce a fresh variable $$a$$ and say that $$a \in A$$. The task is thus
concluded since $$B = \{(a)\}$$ is well-defined and the choice function is $$f = \{(A,a)\}$$.  

Now assume we have two sets $$A_0$$ and $$A_1$$ non-empty. By definition this means
$$\exists x . x \in A \wedge \exists y. y \in B$$.  Using the rules of
first-order logic we can derive $$\exists x, y. (x \in A \wedge y \in B)$$. By
logical deduction we know there is  an element $$a \in A$$ and an element $$b
\in B$$, so we can construct the set 

$$ f = \{(A, a) (B, b)\}$$ 

which is obviously a function. 

Now assume we have a finite sequence of non-empty sets 

$$\mathcal{A}= (A_i)_{i \in \{1,\dots, n\}}.$$

By repeatedly applying existential elimination we can
obtain a finite set of elements in $$\bigcup \mathcal{A}$$. 

- Choose $$x_1 \in A_1$$
- Choose $$x_2 \in A_2$$
- Choose $$x_3 \in A_3$$
- ... 
- Choose $$x_n \in A_n$$

This corresponds to a finite sequence of applications of existential
elimination. It could in fact be rather large, yet in a finite amount of
steps we can construct the set 

$$
f = \{(A_1, x_1), (A_2, x_2), (A_3, x_3), \dots, (A_n, x_n)\}.
$$

To prove $$f$$ is a function we now have to prove that for all $$A_i \in
\mathcal{A}$$ there _exists a unique_ $$x \in A_i$$ such that $$(A_i, x) \in f$$
which is easy to do given how we constructed it. 

As you can see producing a choice function is not a problem when the family of
sets is finite. 

### Infinite Choice
Consider now a (countable, for simplicity) infinite family 

$$\mathcal{A} = (A_i)_{i \in \mathbb{N}}$$.  

In this case, _it is simply not possible in logic to perform infinitely many
existential eliminations followed by infinitely many applications of pairing in
a finite proof_. 

A first naive attempt is to use the axiom of comprehension:

$$f = \{(A_i, x) \mid A_i \in \mathcal{A} \wedge x \in A_i\}$$

However, it is not clear why  $$f$$ should be a function at all since there may
be more than one $$x$$ for each $$A_i$$. In particular, that for each $$x \in
A_i$$ we have a **unique** $$x \in A_i$$.

The issue is essentially that when $$\mathcal{A}$$ is not finite, we cannot simply *write
down* the set $$B$$ or $$f$$ by hand. Instead we have to create a formula and then use set
comprehension.  However, there is no formula of the form

$$(A_0,x_0) \in f \wedge (A_1,x_1) \in f \wedge \dots \wedge (A_n, x_n) \in f \wedge \dots \}$$

since formulas and proofs are finite objects. 

### Uniqueness
Consider now an infinite collection of well-ordered sets, that is sets where the is a well-founded total order between their elements.

$$
\mathcal{A} = (A_i,\le_i)_i\in I
$$

In this case we can simply create a set $$B$$ by picking for each set $$A_i$$ the smalles element: 

$$
B = \{x_i \mid x_i \in A_i \wedge \mathsf{least}(A_i, x_i) \}
$$
where $$\mathsf{least}(A_i, x_i) = \forall y \in A_i. x_i \le y \}$$. Because of the well-ordering on sets, we know that for each $$A_i$$ there is a unique smallest element. 
Hence the mapping $$A_i \mapsto x_i$$ not only is well-defined but it is a function. 

This is similar to requiring that there is a predicate $$P_i$$ such that 

$$
\forall A_i\in \mathcal{A}\, \exists ! x_i. x_i \in A_i \wedge P(A_i, x_i)
$$

This is sometimes called a "functional" predicate because it induces a function. 
In fact, the following derivation is provable in ZF (and technically in every elementary topos): 

$$
\frac{\forall x \in X\, \exists ! y\in Y. P(x, y)}{\exists !f : A\to B. P(x, f(x))}.
$$


### The AC 
The axiom of choice is then the following statement: 

$$
\frac{\forall A \in \mathcal{A}, \exists x. x \in A_i}{\exists f : \mathcal{A} \to \bigcup \mathcal{A}. \forall A_i \in \mathcal{A}. f(A_i) \in A_i }
$$

which needs to be postulated in ZF. 


### The Type Theoretical AC
We are going to show that the AC is derivable in type theory. In fact, we can write a program (or a proof)
$$\text{choice}$$ of the following type:

$$
\begin{align*}
    \text{choice} & : \Pi (A\, B : \textbf{Set}) (R : A \to B \to \textbf{Set}) (\Pi (x : A). \Sigma\, B\, (\lambda y. R\, x\, y)) \to \\ 
    &  \Sigma (A \to B) (\lambda f. \Pi (x : A). f x)
\end{align*}
$$

To construct the proof term first assume $$A,B, R, r$$. The term $$r$$ essentially states that  and then construct a proof term
$$ (\lambda x. \pi_1 (r x), \lambda x. \pi_2 ( r x ))$$.  Here $$r$$ is a proof
that  for every $$x : A$$ returns an element of $$B$$ and because this is a
function already when we go and construct $$f$$ we are essentially using $$r$$. 

So is the AC needed because ZF is classical? not really. Without the AC, ZF is
intuitionistic in the sense that it rejects the excluded middle.  The difference
between $$\exists x \in A. P(x)$$ and $$\Sigma x : A. P(x)$$ is that in the
latter the logic provides a witness $$x : A $$ _and_ a proof of $$P(x)$$ and
this is because the logic is _constructive_ rather than just intuitionistic. 

If you have any comment about this please feel free to drop me an email or
something I would very happy to know more (especially if I said something
wrong). 
