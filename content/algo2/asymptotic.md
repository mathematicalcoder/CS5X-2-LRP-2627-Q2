+++
title="Asymptotic Analysis"
weight=2
[extra]
author="Lawrence Cereñado"
+++

<p style = "text-align:left-align"> In asymptotic analysis, we pay attention to what happens to the running time of an algorithm as the input size n increases and becomes very large. This is convenient, because an algorithm may perform differently across different input sizes. </p>

<p style = "text-align:left-align"> Since we are comparing algorithms as n becomes very large, we are comparing <strong>growth rates</strong> now between algorithms. In order to compare these, we have to be familiar with the following notations describing the algorithm’s complexity as n becomes very large.  </p>


<h2>Asymptotic Notations</h2>

<h3>Big O notation</h3>
<p style = "text-align:left-align"> Given two functions $f(n)$ and $g(n)$, $f(n) \subset O(g(n))$ if there exists positive constants $c$ and $n_0$ wherein: </p> 

$$0\le f(n) \le cg(n), \ \forall n \ge n_0$$

<p style = "text-align:left-align"> Intuitively, this means that eventually, there will be a size ($n_0$) wherein for all size values greater than or equal to it, $f(n)$ will always be less than or equal to $cg(n)$ for some constant $c$. </p>

<p style = "text-align:left-align"> Here’s a visual: </p>


<img src = "https://mathematicalcoder.github.io/CS5X-2-LRP-2627-Q2/images/asymptotic-analysis1.png">



<p style = "text-align:left-align"> Suppose we have $f(n)$ and $cg(n)$. For some constant $c$, at the x-value $n_0$, and for all after x-values after it, $cg(n) \ge f(n)$, serving as an “upper bound” for f(n), and thus we conclude that $f(n) \subset O(g(n))$. </p>

<p style = "text-align:left-align"> <em>Example 1.</em> </p> 

<p style = "text-align:left-align"> Given: $f(n)=n^3+27, g(n)=n+33$, is it true that $f(n) \subset O(g(n))$? </p>

<p style = "text-align:left-align"> Yes this is true. Choose $c=1$ and $n_0=2$. At $n=2$: </p>

<p style = "text-align:left-align"> $f(2) = 8+27 = 35$ and $g(2) = 2+33 =35$. So $f(2)\ge g(2)$. Since $n^3$ grows way faster than $n$, for all $n>2$, $cg(n) > f(n)$. We can also visualize this here: </p> 
<img src = "https://mathematicalcoder.github.io/CS5X-2-LRP-2627-Q2/images/asymptotic-analysis2.png">



<p style = "text-align:left-align"> Here’s another problem: </p> 

<p style = "text-align:left-align"> <em>Example 2.</em> </p> 
<p style = "text-align:left-align"> Given: $f(n)=\log(n)$, and $g(n)=\log_3 (2n) - 1$, determine whether $f(n) \subset O(g(n))$. </p> 

<img src = "https://mathematicalcoder.github.io/CS5X-2-LRP-2627-Q2/images/asymptotic-analysis3.png">

<p style = "text-align:left-align"> Choose $c=1$ and $n_0$ being some value (approximately 2.17). When we graph the two functions, $f$ and $g$, we see that at $n=n_0$ and all n values after it, that $f(n) \ge g(n)$. Thus, we can say that $f(n) \subset O(g(n))$. In this sense, $g(n)$ serves as an upper bound for $f(n)$. </p> 
<h2>Big Ω notation</h2>

<p style = "text-align:left-align"> Given two functions $f(n)$ and $g(n)$, $f(n) \subset \Omega(g(n))$ if there exists positive constants $c$ and $n_0$ wherein: </p> 

$$0\le cg(n) \le f(n), \ \forall n \ge n_0$$

<p style = "text-align:left-align"> Intuitively, this means that eventually, there will be a size ($n_0$) wherein for all size values greater than or equal to it, $f(n)$ will always be greater than or equal to $cg(n)$ for some constant $c$. </p>

<p style = "text-align:left-align"> Here’s a visual example, where $f(n)=n+2$ and $g(n) = \log (2n) + 3 $</p>

<img src = "https://mathematicalcoder.github.io/CS5X-2-LRP-2627-Q2/images/asymptotic-analysis4.png">

<p style = "text-align:left-align"> For some constant $c$ (in this case we let it be equal to 1), at the n-value $n_0$ (approximately 1.47), and for all after n-values after it, $cg(n) \le f(n)$, serving as a “lower bound” for f(n), and we can conclude that $f(n) \subset \Omega(g(n))$. </p>

<h3>Big θ notation</h3>

<p style = "text-align:left-align"> Given two functions $f(n)$ and $g(n)$, $f(n) \subset \Theta(g(n))$ if there exists positive constants $c_1, c_2$ and $n_0$ wherein: </p> 

$$c_1g(n) \le f(n) \le c_2 g(n), \ \forall n \ge n_0$$

<p style = "text-align:left-align"> Intuitively, this means that eventually, there will be a size ($n_0$) wherein for all size values greater than it, $f(n)$ will always be greater than $c_1g(n)$ but always lesser than $c_2g(n)$. </p>

<p style = "text-align:left-align"> For example, given the function: $f(n)=(n-1)^3+1$ and $g(x)=(n-1)^3$, if we want to show that $f(n) \subset \Theta g(n)$, we can pick $c_1=1$ and $c_2=2$, and we see that at $n_0=2$, the inequality is satisfied. In simpler terms, for all values after $n_0$, f(n) is in between $c_1g(n)$ and $c_2g(n)$. </p> 

<img src = "https://mathematicalcoder.github.io/CS5X-2-LRP-2627-Q2/images/asymptotic-analysis5.png">


<h2>Growth of Functions, Running Times as Sets</h2>

<p style = "text-align:left-align"> Recall our analysis of functions. Suppose algorithm A takes $n^2+100$ steps and algorithm B takes $n+10000$ steps. </p> 

<p style = "text-align:left-align"> Initially, for example at n = 1, algorithm A takes less steps than algorithm B, with it A taking just 101 steps and B taking 10001 steps. At n = 10, A takes 200 steps while B takes 10010 steps. But at larger sizes, like n = 101, observe what happens. A takes 10301 steps while B takes 10101 steps. So, at larger sizes, B takes less steps than A. Now let’s formalize our observations.</p> 

<p style = "text-align:left-align"> What we have just observed is the relative <strong>growth of functions</strong> or their <strong>order of growth</strong>. Because of the $n^2$ term in algorithm A for larger and larger sizes, this term will lead to a larger and larger growth in the number of steps or running time the algorithm would take. A larger exponent on a term would give it a higher rate of growth.  </p> 

<p style = "text-align:left-align"> We can also define the growth of functions as a set of functions which asymptotically grow the same way using big-O notation.</p> 

<p style = "text-align:left-align"> For example, all functions which grow quadratically, like $67n^2+120$, $n^2+100$ or $300n^2$ belong to the set of functions where $f(n) \subset O(n^2)$. Here are some common growths of functions, visualized.</p> 

<img src = "https://mathematicalcoder.github.io/CS5X-2-LRP-2627-Q2/images/asymptotic-analysis6.png">


<p style = "text-align:left-align"> Observe that growth of functions like polynomial growths, exponential growths, and factorial growths grow way faster than logarithmic or linear growths. Order of growths can also be referred to as “time complexity” or the “space complexity” of the algorithm based on what we’re analyzing. </p> 

<h2>Guidelines in Giving Asymptotic Notations</h2>

<p style = "text-align:left-align"> When we are giving the growth of a function in terms of big-O, we have to take note of some guidelines. We need to <strong>drop the lower-order terms and ignore the constants</strong> given an algorithm’s running time/space complexity. </p>

<p style = "text-align:left-align"> For example, if an algorithm takes $n^2+\log n+20$ steps, we ignore the lower-order terms $\log n$ and we drop the constant $20$. Thus, the growth of this function is $O(n^2)$. </p>

<h2>References</h2>

<p class = "source" >" Desmos Studio & PBC. (2026). Desmos | Graphing Calculator. Desmos. https://www.desmos.com/calculator </p>
<p class = "source" >" GeeksforGeeks. (2025, July 31). Asymptotic notations for analysis of algorithms. GeeksforGeeks. https://www.geeksforgeeks.org/dsa/types-of-asymptotic-notations-in-complexity-analysis-of-algorithms/ </p>
<p class = "source" >" GeeksforGeeks. (2026, December 5). Order of growth. GeeksforGeeks. https://www.geeksforgeeks.org/dsa/order-o-f-growth/ </p>
<p class = "source" >" Lehman, E., Leighton, F. T., & Meyer. (2021, June 30). 13.7: Asymptotic notation. Engineering LibreTexts. https://eng.libretexts.org/Bookshelves/Computer_Science/Programming_and_Computation_Fundamentals/Mathematics_for_Computer_Science_(Lehman_Leighton_and_Meyer)/03%3A_Counting/13%3A_Sums_and_Asymptotics/13.07%3A_Asymptotic_Notation </p>
<p class = "source" >" Leung, C. & Seneca College. (2022). Asymptotic Notation | Data Structures and Algorithms. https://seneca-ictoer.github.io/data-structures-and-algorithms/B-Algorithms-Analysis/asymptotic-notation </p>
<p class = "source" >" Olawanle, J. (2022, October 5). Big o cheat sheet – Time Complexity chart. freeCodeCamp.org. https://www.freecodecamp.org/news/big-o-cheat-sheet-time-complexity-chart/ </p>
<p class = "source" >" Olawanle, J. (2022, October 5). Big O Complexity Chart. freeCodeCamp. https://paper-attachments.dropbox.com/s_2D428973624E7FC84C7D69D11421DE762BEA6B6F3361231FCDCAE0425D14526F_1664885448372_Untitled.drawio+17.png </p>
<p class = "source" >" Programiz. (n.d. ). Asymptotic analysis: Big-O notation and more. Programiz. https://www.programiz.com/dsa/asymptotic-notations</p> 




