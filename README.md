# Completeness of the lower twin prime exception list below one billion

## Original statement

For each natural number $p<10^9$, the number $p$ is on the twelve-element list exactly when it is a prime congruent to $1$ modulo $6$ without a lower-member representation.

## Source or original work

Serhat Güven, OEIS A401805, revision eight, November 2026.

## Definitions and assumptions

A lower-member representation has positive $k$ and primes $q$ and $q+2$, with $p=k(k+1)+q$.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Lower twin prime representation exceptions in OEIS A401805

https://raw.githubusercontent.com/oeis/oeisdata/a127d46de33c653c365bc87c6eea87620fd4dba7/seq/A401/A401805.seq

File SHA-256: 8159e31c5ac862f02ec6f425c10908a9f89d8c80627174ea3dda6baace2071e6

Comments, conjecture below one billion, line 6

%S A401805 739,907,1579,2851,3607,4153,6073,7789,10663,12637,18451,46807
%N A401805 Primes p congruent to 1 (mod 6) that cannot be written as k*(k+1) + q, where k is a positive integer and q is the smaller member of a twin prime pair.
%C A401805 Conjecturally complete: no further terms below 10^9.
