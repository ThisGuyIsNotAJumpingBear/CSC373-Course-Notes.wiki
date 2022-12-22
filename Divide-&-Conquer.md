# Divide and Conquer

Divide and Conquer problems are problems with size $n$ that can be recursively solved by *dividing* into $a$ subproblems with size $\frac{n}{b}$. The subproblems are identical to the original one and can be separated again until they meet the base case.

## Designing D&C

Designing a D&C solution follows the procedure below:

1. *Set up the division rule:* how do you divide the input of the problem? Note that the pieces you divided would be the next inputs sent to the recursions of your algorithm
2. *Set up the base case*: in which case do you halt your algorithm?
3. *Set up the combination rule*: suppose you get the results back from recursions, how do you combine them together into your final solution?

Your answer to the questions above will be the foundation of your algorithm. After that, figure out the size of your subproblems, the number of recursions, and the combination cost. They are useful in the next section.

## Analyzing Running Time: Master Theorem

Master Theorem is the core of D&C algorithms. Consider if we are dividing a problem with size $n$ into $a$ recursions and $b$ pieces each with size $\frac{n}{b}$ and combination takes $O(n^d)$ time, we can write a formula for it: $T(n) = a T(\frac{n}{b})+cn^d$. Note that $c$ is only a constant that we do not care about, and $T(n)$ is the running time we want. By the Master Theorem, we can observe the upper and lower bond for each algorithms by comparing its values of $a$, $b$, and $d$, as follows:

$$T(n) = \begin{cases}
\begin{align*}
&\Theta(n^d),&a < b^d\\
&\Theta(n^d logn),&a = b^d\\
&\Theta(n^{log_b a}),&a > b^d\\
\end{align*}
\end{cases}$$

If you are a student of UofT, you can find proof of this theorem in CSC263. In most algorithms, the combination step takes linear time, which means we can reduce $d$ to 1 directly. In that case, we have a simplified equation for the theorem. 

$$T(n) = \begin{cases}
\begin{align*}
&\Theta(n),&a < b\\
&\Theta(n logn),&a = b\\
&\Theta(n^{log_b a}),&a > b\\
\end{align*}
\end{cases}$$

It is easy to use this theorem to analyze your algorithm. Suppose you have an algorithm that divides the problem into 4 subproblems, calls 4 recursions, and combines them in linear time:
- You have $a=4,b=4,d=1$.
- By Master Theorem, since $a = b^d$, $T(n) = T(n logn)$.

That's all.


## Examples of D&C

There are various examples for you to reference when studying or reviewing D&C. However, they are not included in the current version of this note. They might be covered in the future, but at this time only the names of some famous problems are listed here for you to explore on the internet.

1. Binary Search
2. Integer multiplication
3. Matrix multiplication
4. Median of an array
5. Closest pair of points









