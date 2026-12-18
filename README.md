# Half-integral asymptotics for two reciprocal pentanomials

The [manuscript](paper/two-families.pdf) and [LaTeX source](paper/two-families.tex) study
$F_{N,\chi}(z)=z^{2N}-(-1)^\chi(z^{N+1}+z^N+z^{N-1})+1$, $N\ge2$.
The expansion concerns the logarithmic measure. Its coefficients depend on $N-3\chi$ modulo six. Two independent derivations use a moving collision and inversion at a fixed endpoint. After two terms the fixed-endpoint proof bounds the error by $3.6N^{-7/2}$ for $N\ge210$. The result concerns a specific example discussed by [Condon, §9.3](https://arxiv.org/pdf/1111.0241#page=22) and [Pengo, slide 8](https://people.maths.ox.ac.uk/panzer/svlpfg/pengo.pdf#page=8).

The paper proves the analytic claims by mathematical argument. Exact computations support the effective bounds and comparisons. PhaseOrder contains only the scalar Lean implications. See the [finite tables](Finite/top50.csv), [joint table](Finite/both50.csv) and [independent verifier](experiments/refine.py). The critical ratio is $(C_1/C_3)^{2/3}$ and cannot be rounded up to 1.097.

## Verification

Start with [reproduction instructions](REPRODUCE.md), the [axiom audit](AUDIT.md) and the [SHA-256 manifest](SHA256SUMS.txt). The proof sources are supplied without third-party dependency trees. These are local results prepared for expert review. No peer review, platform certification or priority claim is implied.

## AI assistance and scope

AI tools assisted in preparing the manuscript, formalization, computations, and documentation. The analytic arguments and the computer-assisted parts are distinguished above. This release has not undergone independent peer review or platform certification, does not resolve the general Lehmer problem, and makes no priority claim.

## Shared analytic companion

The manuscript is also included in the [C release](https://github.com/Orc-Lee-Chem/pentanomial-mahler-lean) so that the root-count and extremum development can be reproduced independently. The shared paper is one result, not two.
