---
title:  "The Axiom of Choice in Type Theory" 
date:   2022-11-25 13:14:21 +0000
permalink: /posts/2022/11/Axiom-Choice/
tags:
  - set theory
  - foundations 
---

The Axiom of Choice (AC) is an axiom that states that the product of a family of
non-empty sets is itself non-empty. This is a rather controversial axiom amongst
mathematicians but in type theory this axiom is provable within the logic. 

There are some misconceptions around this axiom and the reasons why it is
needed. 

For example, as you will see, it is indeed true that the axiom of choice is
connected with the existential quantifier, it is not true however, that we
cannot pick an element out of the existential because the logic is classical.

The first problem is that

> we would need to create a infinite proof using existential elimination for each element of the indexing set

and the second is that 

> the existential quantifier does not ensure there exists **one** element with a particular property in the domain of discourse

These two problems together make the definition of a _choice function_
impossible without (AC). 

### Finite Choice
The main point I want to make here is that the problem of choice is not strictly
connected with intuitionistic logic but more with infinity of sets.  A lot of
times you would hear that the fact that an element exists is not the same a
specifying which element it is. But one has to be careful here because
existential elimination does give us an element **regardless** of whether the
logic is classical or not. In fact, first-order logic allows us to select an
element from a single non-empty set without the axiom of choice. 

To support this claim we consider the problem of choice for finite sequences of
sets. 

Suppose we have $$A \neq \emptyset$$, then by definition $$\exists x. x \in A$$.
Using existential elimination, we can introduce a fresh variable $$a$$ and say
that $$a \in A$$. 

Now assume we have two sets $$A$$ and $$B$$ non-empty. By definition this means
$$\exists x . x \in A \wedge \exists y. y \in B$$.  Using the rules of
first-order logic we can derive $$\exists x, y. (x \in A \wedge y \in B)$$. By
logical deduction we know there is  an element $$a \in A$$ and an element $$b
\in B$$, so we can construct the set 

$$ f = \{(A, a) (B, b)\}$$ 

which is obviously a function. 

Now assume we have a finite sequence of non-empty sets $$\mathcal{A}= (A_i)_{i
\in \{1,\dots, n\}}$$.  By repeatedly applying existential elimination we can
obtain a finite set of elements in $$\bigcup \mathcal{A}$$. 

- Choose $$x_1 \in A_1$$
- Choose $$x_2 \in A_2$$
- Choose $$x_3 \in A_3$$
- ... 
- Choose $$x_n \in A_n$$

This corresponds to a finite sequence of applications of existential
elimination. This could in fact be rather large and yet, in a finite amount of
steps we can construct the set 

$$
f = \{(1, x_1), (2, x_2), (3, x_3), \dots, (n, x_n)\}
$$
To prove $$f$$ is a function we now have to prove that for all $$A_i \in
\mathcal{A}$$ there exists a unique $$x \in A_i$$ such that $$(i, x) \in f$$
which is easy to do given how we constructed it. 

As you can see producing a choice function is not a problem when the family of
sets is finite. 

### Infinite Choice
So far we never needed to define a predicate that uniquely selects an element
from a set $A$.  Instead, we used existential elimination to obtain arbitrary
witnesses and then pairing them into a function. 

We consider a (countable) infinite family $$\mathcal{A} = (A_i)_{i \in
\mathbb{N}}$$ to repeat the same reasoning.

In this case, _it is simply not possible in logic to perform infinitely many existential
eliminations followed by infinitely many applications of pairing in a finite
proof_. 

A first naive attempt is to use the axiom of comprehension:

$$f = \{(A_i, x) \mid A_i \in \mathcal{A} \wedge x \in A_i\}$$

However, it is not clear why  $$f$$ should be a function at all since there may be more than
one $$x$$ for each $$A_i$$. In particular, that for each $$x \in A_i$$ we have a
**unique** $$x \in A_i$$.  

The issue is essentially that when $$X$$ is not finite, we cannot simply *write down* the set by
hand. Instead we have to create a formula and then use set comprehension.
However, there is no formula of the form

$(x_0,y_0) \in R \wedge (x_1,y_1) \in R \wedge \dots \wedge (x_n, y_n) \in R \wedge \dots \}$$

since formulas and proofs are finite objects. 

### Uniqueness
Uniqueness helps in the case of infinite sequences. For example, the following
derivation is provable in ZF (without AC): 

$$
\frac{\forall A \in \mathcal{A} \exists ! x. x \in A_i}{\exists ! f : \mathcal{A} \to \bigcup \mathcal{A}. \forall A_i \in \mathcal{A}. f(A_i) \in A_i }
$$

Assuming for each set $$A_i$$ there exists a unique $$ x \in A_i$$ helps since
the predicate $$P(x,y) = y \in x$$ is _functional_ as required by the axiom
schema of replacement which states that for every functional predicate
$$P(x,y)$$ we can form the set $$\{y \in Y \mid P(x,y) \wedge x \in X\}$$. In
words, the range of a function with domain being a set is a set itself. 

As a side note for the expert who may be reading, this statement is actually
provable inside the logic of any elementary topos. 

However, the same statement is not provable without assuming uniqueness which is
admittedly rather restrictive for our aim. 

Hence the statement

$$
\frac{\forall A \in \mathcal{A} \exists x. x \in A_i}{\exists ! f : \mathcal{A} \to \bigcup \mathcal{A}. \forall A_i \in \mathcal{A}. f(A_i) \in A_i }
$$

has to be accepted as an axiom.  


### Conclusions 
The AC is derivable in type theory simply because we have access to the proof
that for every $$x$$ there exists a $$y$$ such that $$R(x,y)$$. But the reason
why there exists only one is because inhabitants of the dependent product
$$\forall$$ are functions already.

See the code below. 

{% highlight agda %}
choice : ∀ (A B : Set) → ∀ (R : A →  B → Set) → (∀ (x : A) → Σ B (λ y → R x y)) → Σ (A → B) (λ f → ∀ x → R x (f x))
choice A B R r = (λ x →  proj₁ (r x)) , (λ x → proj₂ (r x))
{% endhighlight %}

If you have any comment about this please feel free to drop me an email or
something I would very happy to know more (especially if I said something
wrong). 

###
