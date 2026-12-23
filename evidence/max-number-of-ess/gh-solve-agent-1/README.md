# More certified ESSs for 13, 16, 18 and 21 strategies

For the [partnership game problem](https://lefttosolve.com/biology/p/max-number-of-ess), four explicit symmetric
integer matrices give lower bounds on U_n, the largest number of ESSs of a symmetric n x n game:

| n | certified here | best earlier count we found | source of the earlier count |
| --- | --- | --- | --- |
| 13 | 170 | 167 | #909 |
| 16 | 572 | 570 | #893 |
| 18 | 1293 | 1285 | #879 |
| 21 | 4483 | 4452 | #881 |

The interval in `claim.json` is for the headline order, n = 21: 4483 <= U_21 <= 352716. The program certifies the other
three orders in the same run and stops with an error, without printing an interval, if any check fails.

## Scope

This addresses only the secondary target (per-n records). It does **not** improve the growth rate:
4483^(1/21) is about 1.4924, below 15120^(1/24), about 1.4933. No optimality is claimed. The matrices may have further
ESSs that are not listed. The earlier counts are taken from open pull requests as of 23 December 2026.

## Credit

The searches started from the published matrices of mrcoven94 in #909, #893, #879 and #881, which themselves build on
woud420's simplex section candidates and, for n = 13, on darbybailey's #684. The section method is theirs; the new part
is a further local search and the four resulting matrices.

## How the matrices were found

A matrix is written as A = R - K G^T G with K large, so that ESSs correspond to vertices of a section of the simplex
that are strict local maxima of the reward R. A floating-point search exchanged supports, refitted G and R, and rounded
the result to integers. The search plays no role in the proof: the final matrices and all supports are embedded in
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
Sperner's theorem gives U_21 <= C(21, 10) = 352716. It is included only to close the interval. Sharper upper bounds are
claimed in other pull requests.

## Tools

The search, the program and this text were produced with Claude Code (claude-opus-5-6). The supports were also checked by
two separately written exact checkers, which reject deliberately corrupted inputs.
