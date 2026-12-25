# How an aging spring stops oscillating

A mass hangs on a spring whose stiffness decays with time:

$$x'' + e^{-\epsilon t^p}\,x = 0, \qquad \epsilon \ll 1,\quad p>0 .$$

It oscillates for a long time, then stops and drifts away in a straight line. When does it stop, how fast does it leave, and what changes with $p$?

**Status: unchecked drafts, prepared by Claude (December 2026).** Claude Opus 5.6, an AI system made by Anthropic, did the derivations, proofs, computations, literature search and writing in one extended conversation with Babak Seradjeh, who brought Strogatz's challenge to Claude, supplied the Krisner–Troy paper, and chose which directions to pursue and how to present them. **Neither Seradjeh nor anyone else has yet proofread the text or checked any of the results.** Corrections are welcome.

## Where the problem came from

On December 24, 2026, Steven Strogatz [posed a challenge on X](https://x.com/stevenstrogatz/status/2136298446579757533):

> Use renormalization a la [@NigelGoldenfeld](https://x.com/NigelGoldenfeld) to study this new generalization of the classic "aging spring" problem: [aimsciences.org/data/article/e…](https://doi.org/10.3934/dcds.2025102) I asked my students to identify all relevant time scales, interesting transition behavior, etc. and explore them analytically.

This repository is one answer.

E. V. Krisner and W. C. Troy studied this equation recently for general $p$ in *New insights into the behavior of the classic aging spring problem*, Discrete Contin. Dyn. Syst. **46**, 331–347 (2026), [doi:10.3934/dcds.2025102](https://doi.org/10.3934/dcds.2025102). The case $p=1$ goes back to Cheng and Wu, Stud. Appl. Math. **49**, 183–185 (1970), [doi:10.1002/sapm1970492183](https://doi.org/10.1002/sapm1970492183).

## The papers

1. **[How an aging spring stops oscillating: a renormalization-group view](papers/paper1-freeze-out.pdf)** (12 pages). The main paper: the RG picture, answers to questions raised by Krisner and Troy, and generalizations.
2. **[The freeze-out phase to all orders: projective symmetry and Borel resummation](papers/paper2-all-orders.pdf)** (7 pages). The companion: what fixes the higher corrections, what their divergence means, and the same problem in other fields.

## The results, informally

**It is a race between two rates.** One is the spring's frequency; the other is the rate at which it ages. Their ratio starts tiny and grows exponentially in $\epsilon t^p$. When it reaches order one, the oscillation freezes.

**All these springs freeze alike.** What distinguishes one $p$ from another is a second quantity, the curvature of the aging law. It fades under the RG flow, but only like $1/\ln(1/\epsilon)$. So every case ends up behaving like $p=1$, with logarithmic corrections that can be computed.

**This gives numbers with nothing fitted:** the freeze-out time, the final speed, the number of zeros, and the special values of $\epsilon$ at which the mass never escapes. The predicted number of zeros was right in all 23 test cases, which ranged from 1 to 1019 zeros.

**There is a sharp cutoff.** After a certain time $t_+$, every solution that escapes crosses zero exactly once. In this sense slower aging does oscillate longer, as Krisner and Troy predicted. The theorem extends to general stiffness and to coupled springs.

**The corrections have structure.** The late motion is captured by one complex number, a "freeze-out time" whose real part says when and whose imaginary part says how long. A symmetry acting on it fixes the corrections through fourth order. The full series diverges, and the ambiguity in its Borel sum matches the power-law corrections that the logarithmic series leaves out.

**The same equation appears elsewhere.** With distance in place of time, it counts the bound states of a short-range attractive well. It also describes a quantum state released from a dying trap and the freezing of perturbations in the early universe. The cosmological results recovered here were already known.

## Weak points

- Claude designed and ran the numerical tests as well, so they are not an independent check. The proofs need a human reader. The freeze-out theorem (Appendix A of paper 1) matters most.
- Convergence is only logarithmic, and the error constants are not explicit.
- WKB theory plus matching to Bessel functions already gives the leading result. The RG adds the organization and explains the universality.
- The mode-mixing, damping and nonlinear results are formal asymptotics checked numerically. The Borel resummation is supported by numerical evidence, not proved.
- The literature search was quick, and Cheng and Wu's paper was not read directly. No novelty is claimed.
- Some numerical values differ from those printed by Krisner and Troy. Paper 1 lists them below its table of test cases, without resolving which are correct.

## How the work went

1. **RG analysis.** The two couplings, the ladder of time scales, freeze-out, and comparison with direct integration and with Krisner and Troy's cases.
2. **Open directions.** A first proof of the connection formula, general aging laws, coupled springs with rotating modes, damping and nonlinearity.
3. **Pushing further.** The complex freeze-out time, projective symmetry, and links to scattering, released traps and cosmology.
4. **All orders.** A recursion for the coefficients, their divergence, and Borel resummation, tested on binding thresholds of wells $-Ue^{-r^p}$.
5. **Synthesis.** Everything rewritten as two papers, with a full proof of the freeze-out theorem.

## What is here

| Folder | Contents |
|---|---|
| `papers/` | Both papers: PDF, LaTeX source and figures |
| `notebooks/` | The code behind the checks and figures, with recorded outputs |

The notebook is a record of the work in the order it was done, including attempts that failed. Two cells that only compared details with the published paper are left out. It is not a polished script, and some cells depend on files saved by earlier ones. It uses Python with `numpy`, `scipy`, `mpmath`, `sympy` and `matplotlib`.

To build a paper, run `pdflatex` two or three times inside `papers/`.

## License

Everything here is released under [CC0 1.0](LICENSE).
