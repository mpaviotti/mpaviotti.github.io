---
title:  "The Axiom of Choice in Type Theory" 
date:   2022-11-25 13:14:21 +0000
permalink: /posts/2022/11/Axiom-Choice/
tags:
  - set theory
  - foundations 
---

When someone explains the problem of choice I sometimes hear "the existential
quantifier gives you an element satisfying the predicate but does not really
tell you what element that is". The problem I have with this sentence  is that
it leads the audience to think that the there is a problem with the existential
quantifier being somewhat not as constructive as we would like it to be.  The
problem is not that the Zermelo-Fraenkel set theory (ZF) is classical (is not!)
the problem has more to do with infinity and uniqueness. 

Assume you have an infinite collection of non-empty sets $$\mathcal{A}$$

$$
\mathcal{A} = \{A_0, A_1, A_2, \dots,\} 
$$

In order to construct a choice function $$f$$ such that for each $$A_i$$ we have
$$f(A_i) \in A_i$$ we need to be able to  _choose one_ element from each $$A_i$$
and collect them into one set. 

The problem of doing so has little to do with the existential quantifier. In
fact, any proof of the statement 
 
$$
\exists x. P(x).
$$

yields an object $$c$$ such that $$P(c)$$ via existential elimination. This
regardless of whether the logic is classical or not. In fact, even if you assume
the law of the excluded third (or excluded middle) $$P \vee \neg P$$ and prove
$$\exists x. P(x)$$ without providing a witness we would be able to apply
existential elimination and obtain the object we need. In fact, the excluded
third is only one of the axioms we can use to prove the statement without
providing a witness. 

The problem of constructing a choice set is more connected with *infinity* and
the _axiom schema of separation_. This axiom says that for every first-order
formula there is a corresponding set; the set of all elements satisfying the
given a formula.  In particular,  let $$\varphi$$ be a formula in first-order
logic on a set $$A$$ then we can construct the set 

$$
B = \{x \in A \mid \varphi(x)\}.
$$

The problem is thus to construct a formula $$\varphi$$ suitable for our needs, however
now the issue is that in order to construct it  

> we would need to apply an infinite amount of existential eliminations to collect the elements for each set

and then construct a syntactically infinite formula. This is however not possible since 
formulas and proofs need to be  finite objects.

This would not be a problem if we knew that existential elimination chose a
unique element out of each set. In other words, if each set had some kind of
structure, like a _well-ordering_ that would allow us to single out one
particular element then constructing a set $$B$$ as required would not be a
problem. However, in general 

> sets do not allow us to single out a specific element.

And this is what the sentence I mentioned at the beginning may refer to.  So
there are two issues here: one has to do with *infinity* the other has to do
with *uniqueness*.

The argument that I will make at the end is that in a constructive type theory
both *infinity* and *uniqueness* are built-in, but simply because we define
predicates as functions!. 

### Finite Choice
Consider now one non-empty set $$A \neq \emptyset$$, then by definition
$$\exists x. x \in A$$.  Using existential elimination we can introduce a fresh
variable $$a$$ and say that $$a \in A$$. The task is now concluded since $$B =
\{a\}$$ is clearly well-defined and the choice function can be straightforwardly
defined as well as $$f = \{(A,a)\}$$. 

Now assume we have two sets $$A_0$$ and $$A_1$$ non-empty. By definition this
means $$\exists x . x \in A \wedge \exists y. y \in B$$.  Using the rules of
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

Depending on $$n$$ this could be indeed a rather long - yet finite - amount elimination steps yielding the following choice function: 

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

$$
\mathcal{A} = (A_i)_{i \in \mathbb{N}}. 
$$

In this case, it is simply not possible to perform infinitely many
existential eliminations followed by infinitely many applications of pairing in
a finite proof. 

A first naive attempt is to use the axiom of comprehension:

$$f = \{(A_i, x) \mid A_i \in \mathcal{A} \wedge x \in A_i\}$$

However, it is not clear why  $$f$$ should be a function at all since there may
be more than one $$x$$ for each $$A_i$$. In particular, that for each $$x \in
A_i$$ we have a **unique** $$x \in A_i$$.

The issue is essentially that when $$\mathcal{A}$$ is not finite, we cannot
simply *write down* the set $$B$$ or $$f$$ by hand. Instead we have to create a
formula and then use the axiom schema of separation. In other words, there is no
formula of the form

$$(A_0,x_0) \in f \wedge (A_1,x_1) \in f \wedge \dots \wedge (A_n, x_n) \in f \wedge \dots \}$$

since formulas and proofs are finite objects. 

### Uniqueness
Consider now an infinite collection of well-ordered sets, that is sets where the
is a well-founded total order between their elements.

$$
\mathcal{A} = (A_i,\le_i)_i\in I
$$

In this case we can simply create a set $$B$$ by picking for each set $$A_i$$
the smallest element: 

$$
B = \{x_i \in \bigcup \mathcal{A}\mid x_i \in A_i \wedge \mathsf{least}(A_i, x_i) \}
$$

where $$\mathsf{least}(A_i, x_i) = \forall y \in A_i. x_i \le y $$. Because of
the well-ordering on sets, we know that for each $$A_i$$ there is a unique
smallest element.  Hence the mapping $$A_i \mapsto x_i$$ not only is
well-defined but it is a function. 

This is similar to requiring that there is a predicate $$P_i$$ such that 

$$
\forall A_i\in \mathcal{A}\, \exists ! x_i. x_i \in A_i \wedge P(A_i, x_i)
$$

This is sometimes called a "functional" predicate because it induces a function.
In fact, the following derivation is provable in ZF (and technically in every
elementary topos): 

$$
\frac{\forall x \in X\, \exists ! y\in Y. P(x, y)}{\exists !f : A\to B. P(x, f(x))}.
$$


### The AC 

Given any collection $$\mathcal{A} = (A_i)_{i \in I}$$, the axiom of choice is
formulated as follows: 

$$
\forall i \in I. A_i \neq \emptyset}{\exists f : \mathcal{A} \to \bigcup \mathcal{A}. \forall A_i \in \mathcal{A}. f(A_i) \in A_i }
$$

However, instead of asking explicitly for a function the usual formulation is
given in terms of the infinite product of sets, $\Pi_{i \in I} A_i. 

$$
(\forall i \in I. A_i \neq \emptyset) \Rightarrow (\Pi_{i \in I} A_i) \neq \emptyset.
$$

Asking the the infinite product be non-empty is the same as asking that there is
a function $f : I \to \bicup \mathcal{A}$$ such that $$f(i) \in A_i$$ which is
actually the definition of infinite product. 

### The Type Theoretical AC
To state the AC in type theory assume a family $$A : I \to \mathsf{Set}$$ of
non-empty types. This corresponds to an inhabitation of the following type: 

$$
p : \prod_{i : I} \Sigma_{(x : A(i))} 1
$$

This reads as _for every index $$i$$ there is an element $$x : A(i)$$_. This
element does not need to have any specific property, thus any element would do.
Yet, this assumption already guarantees that for each $$i$$ there is only one
$$x : A(i)$$ associated with it. This is because in type theory we do not have
$$\forall$$ quantifiers  but instead use _dependent products_ whose inhabitants
are functions. 

We then need to prove there exists a function such that for every $$A_i$$ gives
back an element $$x : A(i)$$. The following type states precisely that: 

$$
\prod_{i \in I} A(i)
$$

The proof of this statement is obtained by just assuming an index $$i$$ and then
applying it to the proof $$p$$ and taking the first component of the
constructive existential $$\Sigma$$: 

$$
\lambda i. \pi_1(p(i))
$$
 
So here I'd like to conclude by pointing out that the reason why this works is
because the proof $$p$$ is already a function mapping an infinite "set" of
indices to a witness of $$A(i)$$. Thus there is no obligation to prove the
result is a function. 

Interestingly, there is a more general version of AC. Assume $$I : \mathsf{Set},
A : I \to \mathsf{Set}$$ and $$ B : \Pi_{i : I} A(i) \to \mathsf{Set}$$.  Here
$$A$$ is our family of types (vs sets) and $$B$$ is a type dependent on $$i$$
and elements of $$A(i)$$. This could be for example a predicate stating that
$$A(i)$$ is empty. Then choice is formulated in term of a distributive law 

$$
\prod_{i : I} \Sigma_{a : A(i)} B(i,a) \simeq \Sigma_{f : \Pi_{i :I} A(i)} \prod_{i : I} B (i, f(i)). 
$$

This essentially says that (from left to right) if for each $$i : I$$ there is
one element $$a : A(i)$$ satisfying $$B$$ then there exists a choice function.
Again here the assumption is using a dependent product which has the notion of
function already built-in so this equivalence is kind of obvious in type theory
because the assumption is simply stronger than the one in set theory. 
