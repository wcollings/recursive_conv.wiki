
> [! status-inprog] status
> assigned to #Sam for her first task, 29 May



algo basics:

1. choose pivots
	1. Sort each column (except the last) by largest max element
	2. keep a second list with the indices of said elements, preserving the map between elem and index
		- you'll be left with an array of which cols have the greatest values (see below).
	3. Record which col has which variable we're going to be isolating
		1. If the col with the highest value has now yet been assigned to a variable, assign it now
		2. If it has, go down the list until you find a variable that has not yet been assigned, and assign it to that
	4. Rearrange the rows to be in that order, so that the pivots are on the diagonal
2. For each row ($r_a$):
	1. get the pivot variable $p$
	2. for each _other_ row ($r_b$):
		1. if $r_b[p]=0$, move on
		2. $r_b=r_a[p]*r_b-r_b[p]*r_a$
3. Normalize all the rows
4. Return the final column as the answer

## Subtasks
 - [ ] Sorting algo (for 1.1)
 - [ ] The rest of the algo


# example

(the following is before I rearranged the matrix, so note that the row designations are incorrect now. The numbers are all the same, just which row is which is wrong)

$$
\left[
\begin{array}{ccc|c}
1 & 2 & 4 & 5\\
3 & 7 & 1 & 6 \\
-12 & 3 & 0 & 7
\end{array}
\right]
$$

For this, we sort it to

$$
arr=
\left[
\begin{array}{cccc}
1 & 2 & 4 \\
3 & 7 & 1 \\
-12 & 3 & 0 \\
\end{array}
\right]
\rightarrow
\left[
\begin{array}{c}
1\\
3\\
-12\\
\end{array}
\right]
\left[
\begin{array}{c}
2\\
7\\
3\\
\end{array}
\right]
\left[
\begin{array}{c}
4\\
1\\
0\\
\end{array}
\right]
\rightarrow
pos=
\left[
\begin{array}{c}
2\\
1\\
0\\
\end{array}
\right]
\left[
\begin{array}{c}
1\\
2\\
0\\
\end{array}
\right]
\left[
\begin{array}{c}
0\\
1\\
2\\
\end{array}
\right]
$$
So we would choose:
$$
\begin{array}{ccc}
x_0 & \rightarrow &  c_2\\
x_1 & \rightarrow & c_1\\
x_2 & \rightarrow & c_0\\
\end{array}
$$

and then rearrange the matrix accordingly

Row $r_0$:

$$
\left[
\begin{array}{ccc|c}
-12 & 3 & 0 & 7\\
3 & 7 & 1 & 6 \\
1 & 2 & 4 & 5\\
\end{array}
\right]
$$
$$
\left(3r_1+12r_0\right) \rightarrow r_1
$$


$$
\left[
\begin{array}{ccc|c}
-12 & 3 & 0 & 7\\
0 & 93 & 12 & 93\\
1 & 2 & 4 & 5\\
\end{array}
\right]
$$

$$
(12r_2 + r_0) \rightarrow r_2
$$
$$
\left[
\begin{array}{ccc|c}
-12 & 3 & 0 & 7\\
0 & 93 & 12 & 93\\
0 & 27 & 48 & 67\\
\end{array}
\right]
$$

Row $r_1$:

$$
\left(96r_0-3r_1\right) \rightarrow r_0
$$

$$
\left[
\begin{array}{ccc|c}
-1116 & 0 & -36 & 372\\
0 & 93 & 12 & 93\\
0 & 27 & 48 & 67\\
\end{array}
\right]
$$

$$
\left(93r_2-27r_1\right) \rightarrow r_2
$$

$$
\left[
\begin{array}{ccc|c}
-1116 & 0 & -36 & 372\\
0 & 93 & 12 & 93\\
0 & 0 & 4140 & 3720 \\
\end{array}
\right]
$$
 
 Row $r_2$:

$$
\left(4140r_0+36r_2\right) \rightarrow r_0
$$

$$
\left[
\begin{array}{ccc|c}
-4620240 & 0 & 0 & 1674000\\
0 & 93 & 12 & 93\\
0 & 0 & 4140 & 3720 \\
\end{array}
\right]
$$

$$
\left(4140r_1-12r_2\right) \rightarrow r_1
$$

$$
\left[
\begin{array}{ccc|c}
-4620240 & 0 & 0 & 1674000\\
0 & 385020 & 0 & 340380\\
0 & 0 & 4140 & 3720 \\
\end{array}
\right]
$$

Then normalize each row:

$$
\left[
\begin{array}{ccc|c}
1 & 0 & 0 & -0.362318\\
0 & 1 & 0 & 0.88405\\
0 & 0 & 1 & 0.89855 \\
\end{array}
\right]
$$