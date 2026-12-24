# More certified ESSs for 13, 16, 18, 21, 22 and 24 strategies

For the [partnership game problem](https://lefttosolve.com/biology/p/max-number-of-ess), six explicit symmetric
integer matrices give lower bounds on U_n, the largest number of ESSs of a symmetric n x n game:

| n | certified here | best earlier count we found | source of the earlier count |
| --- | --- | --- | --- |
| 13 | 172 | 167 | #909 |
| 16 | 572 | 570 | #893 |
| 18 | 1308 | 1285 | #879 |
| 21 | 4530 | 4452 | #881 |
| 22 | 6740 | 6720 | open pull requests |
| 24 | 15360 | 15186 | open pull requests (15120 published, Bomze-Schachinger-Ullrich) |

The interval in `claim.json` is for the headline order, n = 24: 15360 <= U_24 <= 2704156. The program certifies the
other five orders in the same run and stops with an error, without printing an interval, if any check fails. In the
official sandbox (one CPU) the whole run took about 5 minutes on a slow laptop.

## Scope

15360^(1/24) is about 1.49428, above the published 15120^(1/24), about 1.49330, so this n = 24 matrix improves the
published lower bound on gamma. It is well below larger growth rates claimed in other open pull requests (for example
#1257), which we have not checked; we do not claim the best known rate. No optimality is claimed for any n. The matrices
may have further ESSs that are not listed. The earlier counts are taken from open pull requests as of 24 December 2026.

## Credit

The matrix for n = 16 comes from a search that started from the published matrix of mrcoven94 in #893, which builds on
woud420's simplex section candidates. The matrices for n = 13, 18, 21, 22 and 24 were found from random
starts (no published matrix as a seed), with a structured search inspired by public candidates: the simplex-section idea
and grids of interchangeable columns plus special cells come from woud420 and from #53 (jaykobdetar), #272 (green87945),
#899, #903 and #907 (mrcoven94), #1132 (0thomas) and #1216 (PengbiaoXuEPFL).

## How the matrices were found

A matrix is written as A = M (R - K G^T G) with K large, so that ESSs correspond to vertices of a section of the simplex
{x >= 0, sum x = 1, G x = 0} that are strict local maxima of the reward R. For n = 13, 18 and 24 the strategies form
several interchangeable columns of equal cells plus single cells (for n = 13: two columns of 4 plus 5 single cells;
n = 18: four columns of 3 plus 6; n = 21: five columns of 3 plus 6; n = 22: five columns of 3 plus 7; n = 24: six columns of 3 plus 6), and G and R are kept invariant under swapping the
columns, which shrinks the search space. A floating-point search annealed the number of section vertices, pushed the
geometry across walls x_i = 0, refitted G and R by BFGS so that all vertices become strict local maxima, and the result
was rounded to integers. The search plays no role in the proof: the final matrices and all supports are embedded in
`run.py`.

## Exact lower bound

All arithmetic uses integers and `fractions.Fraction`; there is no rounding, so the numerical error is zero. For every
listed support I the program checks the three conditions of the contract:

1. Gauss-Jordan elimination on the bordered system A_II x = v 1, sum x = 1 finds a nonzero pivot in every column, so the
   solution is unique, and every coordinate of x is positive.
2. (Ax)_j < v strictly for every j outside I.
3. With b the last index of I, the matrix with entries -(a_ij - a_ib - a_bj + a_bb), for i, j in I without b, represents
   -A_II on {u : sum u = 0} in the basis e_i - e_b. All its elimination pivots are positive, so it is positive definite
   and A_II is negative definite on that hyperplane.

Together these make x a strict local maximizer of x^T A x on the simplex, that is, an ESS. The program also checks that
A is an integer symmetric matrix and that all supports are distinct. Distinct supports give distinct ESSs, so the number
of listed supports is a lower bound on U_n.

## Upper endpoint

The upper endpoint is the standard bound from the problem statement: supports of distinct ESSs form an antichain, so
Sperner's theorem gives U_24 <= C(24, 12) = 2704156. It is included only to close the interval. Sharper upper bounds are
claimed in other pull requests.

## Tools

The search, the program and this text were produced with Claude Code (claude-opus-5-6). The supports were also checked by
separately written exact checkers, including a fraction-free integer one; for n = 13 an exhaustive scan of all 8191
supports finds exactly the 172 listed. The checkers reject deliberately corrupted matrices.
