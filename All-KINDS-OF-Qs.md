## Why columns of A must be same with row of B when we make dot product of two matircs AB?
### (What is meaning of N when we do the  a MxN matric A times NxK matric B?)

Suppose A = [ 1 2 3 ; 2 3 4; 3 4 5]  B = [ 1; 2; 3]

A matric is a linear transposition of 3x3 space, which turn the 3x3 Space S with original base {(1,0,0),(0,1,0)(0,0,1)}
to another 3x3 Space S' with base {(1,2,3);(2,3,4);(3,4,5)}  //ques : right or not? column space vector ???



Suppose  T = [ 1 2 3 ; 2 3 4] , P = [ 1; 2] 

when we do the T*P, it means dot P take a 2 dimesion transposition T(in 3x3 vector form) to another dot P'.



So in general,a matric M in a MxN space make  the original Space O transposed to Space M(O'),

a column space T in M (space M transed from matric M) times P(lower dimension, or even the lowest as a DOT) , P must be in the same space of T. (T means another transposition done by new matric T with n columns of the matric A)
which make the rows of P (matric/vector/dot) equals to columns of subspace T





###[四个基本子空间] [23:35](http://open.163.com/movie/2010/11/D/T/M6V0BQC4M_M6V2ADFDT.html)

find pivots of A[1 2 3 1; 1 1 2 1; 1 2 3 1] 
do row reduction and get R[1 0 1 1; 0 1 1 0; 0 0 0 0]
Herre afeter doing row reduction, row space of R remind the same with A
but Column Space of P is DIFFERENT from A.

## [矩阵空间、秩1矩阵和小世界图][23:50](http://open.163.com/movie/2010/11/2/T/M6V0BQC4M_M6V2AJS2T.html)
dim(ColSpace(A))=rank(A)=dim(RowSpace(A))=dim(ColSpace(Trans(A)))


## [Matrics Arithmetic] Rewrite Ax = λx as (A-λI)x = 0 ??
(A-λI) is a matrict ???

Solved: IF Ax=λx then (A + kI)x= λx + kx. [accroding to big formula of matric multiplication] 
