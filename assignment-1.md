# PHYS 421: Parallel Computing (Fall 2025)  
## Assignment #1: Matrix-matrix multiplication 

**Invite link:** [https://classroom.github.com/a/Wwxs46Z1](https://classroom.github.com/a/Wwxs46Z1)

**Due date:** Saturday September 6 at 23:59

**Deadline extension:** All assignments are automatically granted a 24 hour extension to resolve any possible technical or personal problems

**Points:** 100 points.   

### Purpose
The goal of this assignment is:
1. Learn about matrix-matrix multiplication.  
2. Learn how to write simple programs in a compiled language (C, C++, or Fortran) and build executable files.  
3. Understand basic aspects that define floating-point performance of computations on modern CPUs.
4. Understand the concept o]f cache memory.   

### Introduction and Background

Basic linear algebra operations that involve matrices and vectors, such as multiplying a matrix by a vector or by another matrix, solving a system of linear equations, etc. represent essential building blocks in many sophisticated numerical algorithms. 
Moreover, in many practical applications, the speed with which these basic operations are performed on a computer may have huge effect on the overall performance of the computer program or software. 
Therefore, it is helpful to be aware of the some bottlenecks associated with such simple linear algebra operations. 
In this assignment we will study the multiplication of two square matrices of size $n$. 
Despite its conceptual simplicity, matrix-matrix multiplication has long been of great interest to applied mathematicians. 
To get a taste of the topic, you can read this article in Quanta Magazine: [Matrix Multiplication Inches Closer to Mythic Goal](https://www.quantamagazine.org/mathematicians-inch-closer-to-matrix-multiplication-goal-20210323/).

### Compiled languages
From a conceptual viewpoint, computers are simple devices. In essence, they repeatedly perform basic arithmetic operations (such as adding two numbers, or copying data from one location in memory to another). In order to instruct computers to do something more sophisticated, people write programs in various programming languages. 
There are two distinct ways a program can be translated from a programming language (or script) to machine code that is actually executed on a computer. 
Based on that, computer languages are generally divided into two major categories: compiled languages and interpreted languages. A compiler (examples: C, C++, Fortran, Rust) takes an entire program and converts it into machine code or, in other words, a *binary* file that is stored separately. An interpreter (examples: Bash, Python, Matlab, JavaScript) directly executes instructions written in a programming or scripting language without previously converting them into machine code (note: in reality, some of the interpreted languages may still convert all or part of the executed code into some intermediate platform-independent format, which helps boost performance). Each approach has its own advantages and disadvantages. In order to perform complex numerical simulations in the most efficient way it is important to understand potential bottlenecks associated with using compiled and interpreted languages. In this assignment students will have an opportunity to compare compilers and interpreters when it comes to running routine nested loops. 

## How does one compile a program?

If you are unfamiliar with using compiled languages, please see a short manual in [Compiling_Code.md](../manuals/Compiling_Code.md) 

## Task description

In this assignment you are asked to write a code in C, C++, or Fortran (you can choose what you like best) that does multiplication of two square matrices in several different ways and measures the speed/performance in each case for a range of matrix sizes. You will then need to compare it with the performance of matrix-matrix multimplication written in Python. 

Note that C/C++ and Fortran store matrices (2D arrays) in a different manner. C/C++ (as well as Python) stores matrices by rows (row-major order), while Fortran does it by columns, which serves it its original purpose to reduce the cost of fetching data in mathematical manipulations involving matrices. This difference is something to keep in mind when it comes to reading and writing matrix elements.

Suppose we have two real square $n \times n$ matrices, $A$ and $B$:

$$
A =
\begin{pmatrix}
   A_{11}   &   A_{12}   &   \cdots &   A_{1n}  \\
   A_{21}   &   A_{22}   &   \cdots &   A_{2n}  \\
   \vdots   &   \vdots   &   \ddots &   \vdots  \\
   A_{n1}   &   A_{n2}   &   \cdots &   A_{nn}  \\      
\end{pmatrix},
\qquad
B =
\begin{pmatrix}
   B_{11}   &   B_{12}   &   \cdots &   B_{1n}  \\
   B_{21}   &   B_{22}   &   \cdots &   B_{2n}  \\
   \vdots   &   \vdots   &   \ddots &   \vdots  \\
   B_{n1}   &   B_{n2}   &   \cdots &   B_{nn}  \\      
\end{pmatrix}.
$$
Their product, $C = AB$, is then defined as
$$
C = 
\begin{pmatrix}
   A_{11}B_{11} + A_{12}B_{21} + \ldots + A_{1n}B_{n1}   &   A_{11}B_{12} + A_{12}B_{22} + \ldots + A_{1n}B_{n2}   &   \cdots &   A_{11}B_{1n} + A_{12}B_{2n} + \ldots + A_{1n}B_{nn}  \\
   A_{21}B_{11} + A_{22}B_{21} + \ldots + A_{2n}B_{n1}   &   A_{21}B_{12} + A_{22}B_{22} + \ldots + A_{2n}B_{n2}   &   \cdots &   A_{21}B_{1n} + A_{22}B_{2n} + \ldots + A_{2n}B_{nn}  \\
   \vdots   &   \vdots   &   \ddots &   \vdots  \\
   A_{n1}B_{11} + A_{n2}B_{21} + \ldots + A_{nn}B_{n1}   &   A_{n1}B_{12} + A_{n2}B_{22} + \ldots + A_{nn}B_{n2}   &   \cdots &   A_{n1}B_{1n} + A_{n2}B_{2n} + \ldots + A_{nn}B_{nn}  \\   
\end{pmatrix}.
$$

As one can easily count it, the traditional ``textbook'' version of matrix-matrix multiplication requires $\mathcal{O}(n^3)$ arithmetic operations (to be precise: $n^3$ multiplications and $n^2(n-1)$ additions). However, even if the number of arithmetic operations is fixed, the way how exactly ones performs them on a computer matters a lot.

### Matrix-matrix multiplication methods

Let us define 6 methods that you will be tasked to benchmark in the assignment.

**Method 1.** Multiply each row of matrix A by each column of matrix B exactly how the above textbook formula is written, i.e. for each element of matrix $C$ compute $C_{ij} = \sum\limits_k A_{ik} B_{kj} $. Implement this matrix multiplication as you own user function or subroutine that takes $n$, $A$, $B$ as arguments and returns the result — matrix $C$, where $C=AB$.

**Method 2.** You may notice that in the approach used in method 1, access to the elements of matrix $B$ (in case if you use C/C++) or $A$ (if you use Fortran) in computer memory is not contiguous. This may have some effect on how fast the multiplication is performed. In order to mitigate this problem of non-contiguous access, let us first transpose one of the matrices and then compute $C = A B^{T}$ (if you use C/C++) or $C = A^{T} B$ (if you use Fortran). So in this method, again, implement multiplication as you own function or subroutine that will take $n$, $A$, $B$ as arguments and return the result — matrix $C = A B^{T}$ (or $C = A^{T} B$ if using Fortran).

**Method 3.** The problem with method 1 and method 2, as you will hopefully discover, is that their performance is limited not by the ability of the CPU to do arithmetic operations but by the speed of the memory subsystem, where the matrices are stored. It turns out the main computer memory (RAM) is not fast enough to supply data at a rate that keeps the floating-point unit of the CPU busy at all times. In modern computers, this problem is addressed by introducing small amounts of much faster on-chip memory, so called *cache* memory. In matrix-matrix multiplication, cache memory can be taken advantage of by changing the multiplication algorithm in such a way that matrices are divided into square (or rectangular) blocks. The block size should be small enough for the block to fit into the cache memory entirely. Then instead of multiplying two matrices directly, as in method 1 or 2, one multiplies matrices block by block. You might remember it from your Linear Algebra course that the matrix multiplication rules for matrices consisting of blocks are the same as for matrices consisting of numbers. Your task is to implement multiplication of two matrices as your own function or subroutine that takes arguments $n$, $n_b$, $A$, and $B$, where $0 < n_b < n$ is the block size. Note that when you split big square matrices into smaller square blocks, the last set of blocks may not necessarily be square. Make sure to verify that your matrix multiplication algorithm works as intended and you get correct results.

**Method 4.** Use a Level-3 routine called DGEMM from [BLAS](https://en.wikipedia.org/wiki/Basic_Linear_Algebra_Subprograms) (Basic Linear Algebra Subprograms) library. The subroutines in this library are highly tuned for performance on a specific platform. In Ubuntu 24.04 there are several BLAS implementations that are available to users. One is the `generic` BLAS/LAPACK implementation. In order to link with this library, you should add `-I/usr/include -lcblas -lblas` (in C/C++) or `-lblas -llapack` (in Fortran) as your compile and link flags. Then there is also OpenBLAS. To link with OpenBLAS use the `-lopenblas` flag (C/C++/Fortran). Pick the one which you like — `generic` BLAS or OpenBLAS. They are not the same and may show somewhat different performance even though both are highly tuned and optimized for speed. If you wish you can test both (it is optional). Just keep in mind that you cannot link with both BLAS libraries at the same time (actually you *can* do it, but it gets more complicated and requires some additional complexity steps, which we will not consider here). 

**Method 5.** Repeat method 1, but this time using the interpreted language — Python. You can install and run Python and a few relevant Python libraries in Ubuntu right from command line or, if you prefer, download the [Anaconda](https://www.anaconda.com/download) distribution and use a Jupyter notebook instead. Regardless, implement your own user function to multiply two matrices in Python. In the body of that functions, write nested loops that do the multiplication, just like in the textbook formula. 

**Method 6.** Here again, do matrix-matrix multiplication in Python, but instead of writing your own code/function, adopt some good library that has an efficient matrix-matrix multiplication function available. For example, you can use NumPy or SciPy. For the curious, you may find a way to see which implementation/version of BLAS is actually used under the hood in NumPy or SciPy.

### Specific settings and tasks

* Set up matrices $A$ and $B$ in such a way that they are filled with some random numbers ranging from 0 to 1.

* Find out what is the best way to measure time to execute a code fragment in the language of your choice. Test it. 

* First, determine the optimal block size to be used in method 3. Can you make an educated guess here? If so, explain it. Then generate a plot of compute time, $t$, vs block size,$n_b$, for some large fixed matrix size (say $n=2000$). Interpret your findings.

* Use $n=100, 200, 300, \ldots, m$ to benchmark methods 1-4 and 6. Set $m=3000$ if your computer is very fast. If your computer is on the slower side, or you do not have the patience to wait long for your benchmark runs, you can reduce $m$ to, say, 2000.

* In the case of method 5 you will have to greatly reduce the $m$ value. Determine some reasonable value empirically so that your benchmark calculations do not last forever. Most likely it will be around $m_5=300$ or so. Run the benchmarks for $n=20,40,60,80,100, \ldots, m_5$.

* Your code should output the time per a single multiplication (see next subsection for important considerations).

* Check if the time to perform a single multiplication scales anywhere close to $n^3$. What is the best way to show it graphically that this scaling holds or does not hold?

* Use double precision (FP64) data format for all your matrices. 

* Make sure that in your benchmarking you use an executable build with the highest optimization level in C/C++/Fortran (use `-O3` flag or equivalent).

* Depending on the exact version of Ubuntu and BLAS that you have, method 4 may allow parallelism through multithreading. You are welcome to play with it if you wish, but for benchmarking we want apples-to-apples comparison, so let us not use parallelism. It can be easily disabled by setting these environmental variables before you run your benchmarks:
`OMP_NUM_THREADS=1` and `OPENBLAS_NUM_THREADS=1`.

* Provide the benchmark data (timings) both in a table and graphical form.

* Explain and iterpret your findings about all multiplication methods.

* Do some back-of-the-envelope flops per second (GFLOPS) analysis and estimate how close you got to the *harware limit* with each method. Calculate the total number of floating-point operations for the multiplication (for a specific $n$) and divide it by the runtime. Use the internet or AI assistants to find the GFLOPS specs for your CPU (for a single core) and compare it with what you achived in your benchmarks.

* This is an optional task and you should do it only if time permits. It could be fun to explore vectorization options in your CPU. Try compiler flags for auto-vectorization (e.g. `-O3 -march=native -ftree-vectorize`; google for relevant info). Does it improve the performance, in particular in methods 1-3? If so, by how much?

### Important considerations

* Use your local computer for calculations, not some cloud service. 

* Make sure that you measure the time that it takes to do the matrix multiplication only. Exclude things such as setting matrix elements to random numbers, transposition, copying matrices from one array to another, etc, from your time measurements. We are interested in benchmarking matrix-matrix multiplication only, not the entire program code.

* Make sure that your timings are consistent. You should run your code more than once and see if you get approximately the same timings. Note that the clock speed in modern CPUs is dynamic and depends on the thermals. Make sure that at the time you run your benchmarks you have no other heavy programs running in the background on your computer that may take a lot of CPU resources and use a large fraction of your RAM bandwidth.

* The amount of time to multiply matrices scales rapidly with the matrix size, $n$. For quality of your benchmarking it is highly recommended to repeat calculations multiple times (add a simple loop in your code) for small matrices so that the total time for a particular measurement (say for $n=200$) is not too short. Then divide the time measurement in seconds by the number of repetitions of that loop. The benchmark calculation for a specific $n$ value should **not** run for microseconds as in this case you risk getting misleading time measurements due to big fluctuations. Ideally, you want to make sure that it runs for a few tens of seconds (or at least a few seconds) on your computer regardless of the $n$ value. You can adjust the number of repetitions in the loop to scale roughly as $1/n^3$ (more repetitions for small matrices, fewer repetitions for large matrices, so that the time is comparable).

---

### Checklist
- Report file `report_a1_<lastname>.pdf` (LaTeX source is optional)
- C, C++, or Fortran source of your program that benchmarks matrix-matrix multiplication (methods 1-4)
- Python source that benchmarks matrix-matrix multiplication (methods 5-6).
- README.md file with any relevant explanations how to build and run things.

