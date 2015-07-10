Welcome to the N-queen-Solver wiki!

## Assignment 4: N-Queens Problem

**_Introduction_**. In this assignment, you will solve the famous -Queens problem. You will model the problem first as a
constraint satisfaction problem (CSP). You will then write a backtrack algorithm that will solve the CSP. In addition, you
will also use minimum remaining (MRV) value heuristic for variable ordering and forward checking. You will need to
print a valid solution first followed by all valid solutions of the problem.

**Problem definition**. An  queens problem asks you to place  queens in an  ×  chessboard so that no two queens
attack each other. The following figure shows a valid solution of -Queens problem for  = 8 where Q indicates a
placement of a queen.

**N-Queens as a CSP**. First, we will model the problem as a CSP.
We will assume  variables 
X1,X2,X2 , … Xn,  where

1. Each variable  represents the column # of the queen in the  i−th row.

2. Each variable  can have one of the eight values: 1, 2, … ,8.

3. A variable Xi = j  implies that in the i-th row a queen is placed in  j− tℎ column

The complete assignment description can be found [here](https://github.com/rakinhaider/N-queen-Solver/blob/master/N-Queens-CSP-Assignment.pdf).