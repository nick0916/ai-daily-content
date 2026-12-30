---
id: inbox_eee4d0c2
date: 2026-12-07
source_ref: "[[00-inbox/2026-12-07/1320-lobsters-ai-what-ai-math-is-like-a-look-into-the-sub-fab1]]"
title: "What AI math is like: a look into the sub-n-log-n multiplication algorithm"
url: https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html
source: lobsters-ai
published_at: 2026-12-07T18:14:13-06:00
fetched_at: 2026-12-29T14:08:58.872445+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "用改良的 FFT 思路解析一個次 n·log n 的整數乘法演算法，這是 AI 發現的結果。 **Why** 作者指出近期 AI 多項演算法發現多屬 galactic 結果：漸近上快，但常數大到實際規模無用，因此想探討這類發現的意義。 **How** 把多維 FFT 依質數維度分解、並行化成 k 維 Walsh transform，再用 shear 操作與中繼線（center/side wire）減少非線性步數。 **What** 文中演算法的漸近時間為次 n·log n，比經典的 O(n·log(n)^{1+ε}) 更快；作者說明它「already not optimal」，本身不具實用價值。"
key_points:
  - "基準：經典 O(n·log(n)^{1+ε}) 整數乘法靠 FFT，改良版以質數維度的多維分解搭配 Rader、Bluestein 等分解來實作 FFT"
  - "核心技巧：允許 odd-weight、even-intersection 的非軸向 direction，並以 center wire 與 side wire 作為中繼，減少每對 (X, Y) 的步數"
  - "作者觀點：文中同時列舉 AI 的其他發現（矩陣乘法 O(n^{9/4})、反駁指數時間假設等），作者認為 AI 演算法發現的實際意義值得討論，而非直接採用"
tags: [integer-multiplication, fft, algorithm-discovery, galactic-algorithms, ai-math]
topics: [research.training, engineering.architecture]
importance: 4
novelty: 4
insight_quality: 4
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## What AI math is like: a look into the sub-n-log-n multiplication algorithm

用改良的 FFT 思路解析一個次 n·log n 的整數乘法演算法，這是 AI 發現的結果。

**Why** 作者指出近期 AI 多項演算法發現多屬 galactic 結果：漸近上快，但常數大到實際規模無用，因此想探討這類發現的意義。

**How** 把多維 FFT 依質數維度分解、並行化成 k 維 Walsh transform，再用 shear 操作與中繼線（center/side wire）減少非線性步數。

**What** 文中演算法的漸近時間為次 n·log n，比經典的 O(n·log(n)^{1+ε}) 更快；作者說明它「already not optimal」，本身不具實用價值。

### 重點
- 基準：經典 O(n·log(n)^{1+ε}) 整數乘法靠 FFT，改良版以質數維度的多維分解搭配 Rader、Bluestein 等分解來實作 FFT
- 核心技巧：允許 odd-weight、even-intersection 的非軸向 direction，並以 center wire 與 side wire 作為中繼，減少每對 (X, Y) 的步數
- 作者觀點：文中同時列舉 AI 的其他發現（矩陣乘法 O(n^{9/4})、反駁指數時間假設等），作者認為 AI 演算法發現的實際意義值得討論，而非直接採用

**原文：** [lobsters-ai](https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

What AI math is like: a look into the sub-n-log-n multiplication algorithm

Sub n-log-n
multiplication, at a high level

Implementing an FFT with
Walshes

Implementing
a Walsh with slightly less than O(n * log(n)) work

What lessons can we
learn from all this?

Recently, AI has made a significant number of algorithmic
discoveries: sub-n-log-n
integer multiplication , matrix
multiplication in O(n 9/4 ) , disproving
the exponential time hypothesis , a quantum
quasi-polynomial attack on lattices , and there are reports of more
cryptographic attacks soon to come. As of the time of this writing, the
most-feared is a rumored O(n 1/3 ) attack on elliptic curves,
which would move some existing real-world cryptography deployments into
the realm of (albeit very very expensive) practical attackability.
However, most - but not all - of the results appear "galactic" -
impressive asymptotic runtimes, but with constant factors so large that
they do not matter at any practical sizes.

This article will describe in detail one of the above results
- specifically, how sub-n-log-n multiplication works . The goal
of this is not to gain any direct value from a particular multiplication
algorithm that is galactic and in any case already
not optimal . Rather, it's to shine a light on some deeper questions
that the above results have caused many of us to start pondering:

To understand sub-n-log-n multiplication, we need to first understand
the "classic", quite elegant, \(O(n *
log(n)^{1+\epsilon})\) algorithm for multiplying two
integers. Here is how it works:

The core ingredient is the Fast Fourier
Transform (FFT) (note: sometimes you will see people saying
"number-theoretic transform" (NTT) instead). The algorithm:

The algorithm is \(O(n *
log(n)^{1+\epsilon})\) because:

In our improved algorithm, we will keep the above fundamental
structure, except we will implement the FFT (and inverse FFT, which as
you can see above is basically the same thing with a tiny tweak) in a
different and asymptotically more efficient way.

Here, instead of working over a power-of-two width, we will work over
a width that is a product of distinct primes. As it turns out, if you
reorder \(p_1 *
p_2 * ... * p_k\) values into a k-dimensional
hyper-rectangle, where index \(x\) in the full list gets put into
position \((x\
mod\ p_1, x\ mod\ p_2\ ...\ x\ mod\ p_k)\) , then you do a
size \(p_i\) FFT
along each axis, and then you shift back, you get a valid FFT of the
whole thing. Here's what this looks like for 3 × 5:

For this kind of decomposition, you can only use each prime once.
Hence, as the width goes up, the primes you use will get bigger and
bigger - scaling roughly with \(log(w)\) . Fortunately, we have
efficient - less concretely efficient but still asymptotically \(O(n *
log(n)^{1+\epsilon})\) - ways to do these FFTs. One of
these is Rader's
algorithm . Here's what a size-3 Rader looks like internally:

The core ingredient in each of the Raders is the " \(\sqrt{NOT}\) gate", the 2×2 matrix
that we multiply the pair of values by in each "butterfly" step. This
matrix is called \(\sqrt{NOT}\) because if you apply it
twice it sends \((a,
b)\) to \((b,
a)\) . Larger Raders are similarly a mix of \(\sqrt{NOT}\) matrices and per-item
multiplications at specific points.

Now, here is the core trick. Instead of doing the FFTs along each
dimension (ie. each prime) one after the other, we do all of them in
parallel. We structure it so that the butterflies are done at the
same time wherever possible. Whenever there are butterflies
happening along k dimensions simultaneously, we replace them with a
k-dimensional Walsh transform.

The paper also uses a different advanced FFT algorithm that similarly
can be broken down into parts that get tensored with each other: Bluestein's
algorithm .

Now, what is a k-dimensional Walsh transform? The simplest definition
to understand is: it's the function that you get by arranging \(2^k\) numbers into a \(k\) -dimensional hypercube and then
applying the \(\sqrt{NOT}\) matrix along one
dimension at a time. But the point here is that we will have an
algorithm that can do k-dimensional Walsh transforms - at least if \(k\) is
large and there's a heck of a whole lot of transforms that can be run in
a batch - just a little bit faster .

( Technically, this is slightly different from what's formally
called a Walsh transform, but the two are equivalent and can be
transformed into each other with a simple per-element multiplication
layer)

Now, let's focus on the remaining problem. You have a heck of a lot
of Walshes, and you want to compute them slightly faster. First, let's
remember what a Walsh is. You have \(2^k\) values in a \(k\) -dimensional hybercube, and you
apply the \(\sqrt{NOT}\) matrix along one axis
(ie. dimension) at a time.

We'll depict it like this:

At each point, we track each hypercube's "type" (the AI paper uses
"frame"). The type refers to the "step" along a Walsh that a
partially-Walshed hypercube is at. You can add or subtract together
hypercubes of the same type, but not of different types. For now, we are
representing types via a bitfield, the 1s are the axes that have already
been transformed along.

Now, let's do something that is not yet useful, but is interesting.
Let's say we have two Walshes. One thing that is valid to do is: instead
of treating the starting state as \(000...0\) and the ending state as \(111...1\) ,
you can make the starting state whatever you want, as long as the ending
state is the exact opposite. Here, we'll make the starting state \(100...0\) and
the ending state \(011...1\) :

Now, let's add some more moving parts. We will introduce a "shear"
phase that does a series of additions and subtractions, to put X into
the position of the Y and vice versa:

Here, you can already see the goal that we are getting towards. The
left value starts at \(100...0\) and ends at \(111...1\) ,
and the right value starts at \(000...0\) and ends at \(011...1\) . So
in principle, we're only moving \(2k-2\) steps. But there's a problem:
to get the right value to be in a compatible "type" to the left value,
we need to flip its first bit to \(1\) at some point, and then we need
to flip it back to \(0\) . So we're still doing \(2k\) steps.
That is what the remaining construction will be fixing.

(We're also doing extra linear work with the shears, but remember:
Walshes are super-linear and linear work is linear, so reasoning purely
asymptotically, linear work does not matter)

Here is the full construction. For now, we will track only one of the
three shears:

There are several new ingredients here.

First of all, "types" are no longer just a bitfield of
axes . As it turns out, you can do a Walsh not just by going one
axis at a time, but also by going one direction at a time, eg.
a diagonal that moves along the first, third and fourth axis
simultaneously is a direction.

The main rule is that the directions must be odd-weight and
even-intersection. That is, instead of \(\sqrt{NOT}\) -ing each pair of values \(x\) and \(y\) which
differ along only one coordinate in the hypercube, you can choose a
direction \(d_i\) , and \(\sqrt{NOT}\) each pair \((x, x \oplus
d_i)\) (that's xor). The \(d_i\) must have an odd number of
ones, and any \(d_i
\land d_j\) (that's and) must have an even number of ones.
(The mathematical term for this pair of criteria is "orthonormal over \(F_2\) ").

Directions of weight 3 mod 4 must also use \(\sqrt{NOT}^{-1}\) instead of \(\sqrt{NOT}\) .

Introducing non-axis-parallel directions is crucial because over \(d\) dimensions, there are only \(d\) axis-parallel directions, but
once you allow weight-3 directions, there are \(\approx
\frac{d3}{6}\) of them. This lets us have \(\approx
\frac{d3}{6}\) \((X, Y)\) pairs, and our approach for
saving a step on each of those wires (so, \(O(d3)\) savings) involves
introducing \(d\) "center" wires that will have to
incur \(O(d2)\) "extra" steps.

Second, instead of shearing between each \(X\) and \(Y\) directly, we are using
go-between wires.

Third, we are using some clever geometry to make sure that
most of the go-between wires assigned to a particular \(X\) never need to interact with that \(X\) . This
is crucial, because each \((X, Y)\) pair as assigned gets a
direction \(D\) ,
and:

The solution is to create two types of go-betweens, called side wires and center wires . Roughly,
center wires are a small number of wires that carry a lot, but not all,
of the information about \(X\) , and side wires apply the
corrections.

For each \((X,
Y)\) pair, there is one side wire for every other
direction that is orthogonal to that pair (ie. intersects along 0 or 2
axes). There are only \(d+1\) center wires: one for each
dimension (ie. axis), plus one global center wire.

The problem we are solving: how to add \(X\) to \(Y\) ?

The solution:

In the first \(d\) center wires, the k'th wire gets
the \(X\) value
from each direction that contains axis \(k\) . The last wire gets all \(X\) values.
Thus, in total, for example, if we take the \(d=5\) case, \(c_1\) gets
the X values from directions \(123, 124, 125, 134, 135,
145\) (here, "123" is the direction that goes along the
first, second and third dimension), and the final \(c_*\) wire
gets all ten directions.

Then, if you want to recover just the value for direction \(123\) , you
do:

Sides with zero intersecting axes get a
plus, sides with two intersecting axes get a minus. In this example
(five dimensions), zero intersection is not possible so all sides get
subtracted, with six or more dimensions it becomes possible so some
sides will get added.

And that whole expression
equals:

\(= \frac{1}{2} * 2 * 123
\\ = 123\)

Now, to do this adding and subtracting
inside of a gadget where we can "borrow" wires that are themselves
values we are computing over, we do a standard reversible-computing
trick: if some go-between wire s has a pre-existing value you don't
know, and you want to use it to add x to wire y, then you first subtract
s from y, then add x to s, then add s to y, then subtract x from
s:

The diagram further above is basically this, except with the role of \(s\) split
between \(S\) wires
and \(C\) wires.

What have we done here?

We have added \(X\) into \(Y\) through a combination of center wires and side
wires. Each side wire never shares a type with \(X\) . It only shares a type with a
different \(X'\) ,
that is perpendicular to the \(X\) we
are focusing on. Hence, if \(X\) has direction \(D\) , the side wire's path is: 0 → D → ALL-BUT-D → ALL,
which is a valid "path" for a Walsh. The center wires have to go back
and forth between type 0 and type ALL, but that's fine because there
are \(d+1\) center wires for \(\approx
\frac{d3}{6}\) \((X, Y)\) pairs.

Thus, in total, we have "wasted" \(2d(d+1)\) extra steps moving the
center wires back and forth between types, and gained two steps among
each \(\approx
\frac{d3}{6}\) \((X, Y)\) pairs. And so, it seems
like we win: we've done \(N\) Walshes with \(O(N)\) linear work plus slightly-less-than- \(N\) nonlinear work.

To wrap this up, there are two further steps we have to take.

First, the above was one shear. To do a genuine swap \((X, Y)\) to \((-Y, X)\) ,
we need to do three shears.

Here is how we do this. Instead of giving each \((X, Y)\) pair a direction \(D\) , we arrange the dimensions into
a cube, and give each pair a triplet (D 1 ,
D 2 , D 3 ) . Then, to do the three shears, we
"tensor" the operation. We arrange all the directions that a pair needs
to move through in a cube. We start \(X\) with type (D 1 x
D 2 x D 3 ) , and \(Y\) and \(S\) (each side wire) both at
zero:

In the first shear, the direction of movement is (something x D 2 x D 3 ) . Thus, at the end of the first shear, here are
the new types:

Or in other words:

For the second shear, we will need new side wires, because we need
side wires that start from type 0. The direction of movement is (ALL x
something x D 3 ), so each "step" ex

[... truncated for safety ...]

</details>