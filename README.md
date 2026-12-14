# Singlet-Fraction Transport in a Noisy Engineered XX Spin Chain

**Entanglement distribution protected by a modified CSS code**

This project studies error-corrected entanglement preservation in an engineered one-dimensional XX spin chain. It extends Kay's 15-qubit modified Calderbank–Shor–Steane (CSS) protocol from single-state transfer fidelity to a state-independent Bell-singlet benchmark. The encoded protocol is evaluated under Pauli errors, continuous Lindblad noise, readout timing jitter, and static coupling disorder, and is compared with an unencoded 15-spin chain.

> **Scope of the numerical study:** The simulations use a full-chain configuration with `M = N = 15` and read out after a complete revival cycle, `T_rev = π`. They study entanglement preservation through noisy chain evolution, not spatial endpoint transfer of an encoded block across additional uninitialised spins (`M < N`). The latter is discussed as a future extension.

## At a glance

- **Physical system:** 15-qubit engineered nearest-neighbour XX spin chain.
- **Encoding:** Three 5-qubit inner blocks forming a 15-qubit asymmetric modified CSS code.
- **Reference system:** One isolated spectator qubit, giving a 16-qubit Bell-singlet protocol.
- **Ideal transfer/revival times:** `t₀ = π/2`, `T_rev = 2t₀ = π`.
- **Decoder:** Exact block-wise recovery over 4,096 inner bit-flip syndromes and 16,384 total stabilizer branches.
- **Main result:** Every single mid-flight `Z` error is corrected exactly across all 15 sites. Under continuous dephasing, the encoded chain retains singlet fraction above the classical threshold up to `γ* = 0.1056 ± 0.008`, but its advantage over the unencoded chain ends at `γ_BE = 0.0228 ± 0.005`.

## 1. Motivation and physical model

An engineered spin chain can transfer quantum information through passive Hamiltonian evolution, avoiding a sequence of intermediate swap gates. The challenge is that a local error introduced during propagation can spread into a correlated error across the chain. Conventional quantum error-correcting codes are not automatically suited to this error structure.

The XX model is special because it maps to a free-fermionic system under the Jordan–Wigner transformation. Its dynamics linearly mix Majorana operators. A local phase error therefore retains a two-Majorana structure during evolution, which makes it possible to remove the resulting correlated error pattern using Kay's modified CSS decoding procedure.

The chain Hamiltonian is

$$
H = \frac{1}{2}\sum_{n=1}^{N} B_n Z_n + \frac{1}{2}\sum_{n=1}^{N-1} J_n (X_n X_{n+1} + Y_n Y_{n+1}),
$$

with zero local fields and engineered couplings

$$
B_n = 0, \qquad J_n = \sqrt{n(N-n)}.
$$

For this coupling profile, an excitation is mirrored across the chain at `t₀ = π/2`; evolution for `T_rev = π` produces a full revival in the ideal model. The numerical implementation uses `N = 15` and zero-based site indices `m = 0, …, 14`.

## 2. Entanglement-preservation protocol

Rather than testing the channel on one selected input state, the protocol prepares a Bell singlet between:

1. an isolated spectator qubit `A`, retained outside the chain; and
2. a logical qubit encoded across all 15 chain spins.

The encoded state is evolved under the XX Hamiltonian, with noise applied during the evolution where appropriate. At the end of the full revival cycle, the modified CSS decoder recovers the logical qubit. The spectator and decoded logical qubit form a two-qubit state `ρ_AB`.

The main performance measure is the fixed-reference singlet fraction

$$
f = \langle \Psi^- \vert \rho_{AB} \vert \Psi^- \rangle, \qquad \lvert \Psi^- \rangle = \frac{\lvert 01 \rangle - \lvert 10 \rangle}{\sqrt{2}}.
$$

The value `f = 1/2` is the uncompensated classical teleportation threshold. Entanglement negativity `N` is also computed: it distinguishes actual loss of entanglement from a deterministic logical Pauli rotation that changes the Bell-state reference frame while leaving the pair entangled.

## 3. Encoding and modified CSS decoder

The 15 physical spins are divided into three 5-qubit blocks, `B₀`, `B₁`, and `B₂`. Each block is prepared in one of the GHZ states

$$
\lvert GHZ^{\pm} \rangle = \frac{\lvert 00000 \rangle \pm \lvert 11111 \rangle}{\sqrt{2}},
$$

and the three blocks form the logical basis of the asymmetric CSS code.

The code has 14 independent stabilizers:

- 12 inner bit-flip stabilizers, comparing qubits within each 5-qubit block;
- 2 outer phase stabilizers, comparing the three encoded blocks.

The decoder uses two linked passes:

1. **Bit-flip identification and bridge removal.** The first syndrome identifies up to two bit-flip locations per inner block. The recovery applies the corresponding `X` corrections and unwinds the associated Jordan–Wigner `Z` tails according to the parity of bit flips to the left.
2. **Residual phase correction.** The second syndrome corrects the remaining phase errors. It uses the first-pass locations to resolve the two-block alias that would be ambiguous under a stand-alone three-block majority vote.

The implementation evaluates all `4,096` inner bit-flip syndromes and four outer phase syndromes, for `16,384` mutually orthogonal stabilizer branches in total. A block-wise lookup decoder is used to assemble the recovered branch amplitudes into the two-qubit density matrix.

## 4. Numerical methods

### Free-fermionic time evolution

For `N = 15`, the full chain statevector has `2¹⁵ = 32,768` amplitudes. Instead of constructing and exponentiating a dense many-body Hamiltonian, the implementation obtains the single-particle unitary from the `15 × 15` hopping matrix and decomposes it into adjacent two-mode Givens rotations and single-mode phases. Applying these rotations to the many-body statevector gives evolution across all excitation-number sectors to machine precision. The report records agreement at approximately `10⁻¹⁵` and an approximately `130×` speed-up over sparse matrix-exponential propagation.

Single-qubit Pauli operators are applied through bitwise amplitude indexing and sign/phase updates. These routines were checked against an independent sparse-matrix construction.

### Exact continuous-noise trajectories

Continuous Pauli noise is simulated using a quantum-jump unraveling of the Lindblad equation. For each channel `P ∈ {X, Y, Z}`, jumps form a homogeneous Poisson process with total rate `Nγ`. Each trajectory samples a jump count, jump times, and chain sites; the state evolves unitarily between jumps. The same jump realisation is applied to both logical components of the encoded singlet. The trajectory density matrices are then averaged to estimate the noisy two-qubit output state.

This avoids direct storage and integration of the full `2¹⁵ × 2¹⁵` density matrix. Individual trajectories are propagated without Trotter splitting; Monte Carlo sampling is used for the ensemble average.

### Decoded-state construction

For every syndrome branch, the decoder obtains the logical amplitudes of the two encoded basis states. The branch amplitudes are collected into a `4 × 16,384` matrix `Φ`, and the decoded two-qubit state is constructed as

$$
\rho_{AB} = \Phi\Phi^{\dagger}.
$$

The singlet fraction and negativity are then evaluated directly from `ρ_AB`.

### Unencoded reference

The baseline uses the same 15-site engineered XX chain and revival time, but sends one half of the Bell singlet as a single excitation at site 0 while the other 14 chain spins start in `|0⟩`. Its singlet fraction is evaluated from the final amplitude `v₀` at the receiving/reference site:

$$
f_{\mathrm{unenc}} = \frac{\lvert 1+v_0 \rvert^2}{4}.
$$

## 5. Experiments and reproducibility parameters

The report specifies the following numerical experiment settings.

| Experiment | Configuration |
|---|---|
| Chain and code | `M = N = 15`; `Jₙ = √(n(N−n))`; `Bₙ = 0`; `t₀ = π/2`; `T_rev = π`; three 5-qubit blocks |
| Single mid-flight Pauli error | `Pₘ ∈ {Xₘ, Yₘ, Zₘ}` at every site `m = 0, …, 14`; six uniformly spaced hit times in `[0.15, π−0.15]` |
| Continuous encoded Pauli noise | `γ ∈ {0, 0.005, 0.01, 0.02, 0.03, 0.05, 0.07, 0.10, 0.14}`; 120 trajectories per grid point and channel; RNG seeds 101 (`Z`), 208 (`X`), 315 (`Y`) |
| Unencoded dephasing baseline | Same `γ` grid; 4,000 trajectories per point; seed 42 |
| Readout timing jitter | 21 readout points with `t = κT_rev`, `κ ∈ [0.90, 1.10]` |
| Static coupling disorder | `Jₙ → Jₙ(1+ϵₙ)`, with `ϵₙ` uniform on `[-f_dis, f_dis]`; 11 values of `f_dis ∈ [0, 0.10]`; 150 encoded chains (seed 2026), 500 unencoded chains (seed 9090), and a matched 150-chain comparison at `f_dis = 0.10` |

Thresholds are extracted from the first downward crossing of `f = 1/2` using linear interpolation. The report gives Monte Carlo standard errors of the mean and propagates them to the threshold estimates.

## 6. Principal results

### Single mid-flight Pauli errors

| Error | Mean singlet fraction `f` | Mean negativity `N` | Observation |
|---|---:|---:|---|
| `Z` | 1.0000 | 0.5000 | Every single `Z` error is corrected exactly at all 15 sites. |
| `X` | 0.5001 | 0.3018 | Not corrected in the bulk; the left-boundary error can act as a deterministic logical bit flip. |
| `Y` | 0.4953 | 0.3018 | Not corrected in the bulk; the left-boundary error can act as a deterministic logical bit flip. |

At the left boundary (`m = 0`), `X₀` and `Y₀` give fixed-reference `f = 0` while preserving maximal entanglement (`N = 0.5`). This is a logical-frame change, not entanglement death.

### Continuous Lindblad Pauli noise

| Noise channel | Quantum-advantage limit `γ*` (`f = 1/2`) | `f` at `γ = 0.02` | `f` at `γ = 0.05` |
|---|---:|---:|---:|
| `Z` (dephasing) | `0.1056 ± 0.008` | `0.9109 ± 0.018` | `0.6195 ± 0.027` |
| `X` | `0.0438 ± 0.004` | `0.6819 ± 0.025` | `0.4628 ± 0.023` |
| `Y` | `0.0459 ± 0.004` | `0.6550 ± 0.026` | `0.4759 ± 0.024` |

The code corrects every single `Z`-jump trajectory, so dephasing-induced degradation begins with trajectories containing two or more jumps. Single `X` and `Y` jumps are not generally corrected, resulting in lower noise thresholds.

### Encoded versus unencoded benchmarks

- The encoded chain outperforms the unencoded chain at sufficiently low dephasing rates, but the curves cross at the QEC break-even rate `γ_BE = 0.0228 ± 0.005`.
- Above this break-even point, the 15 physical spins in the encoded state accumulate phase jumps more frequently than the single excitation in the unencoded reference.
- The encoded timing-jitter threshold is `|δt|/T_rev = ±8.78%`; the unencoded baseline remains above `f = 1/2` over the simulated `±10%` window.
- At `f_dis = 0.10`, the primary disorder sweep gives mean `f = 0.9241 ± 0.0050` for the encoded chain and `0.9402 ± 0.0017` for the unencoded chain.

### Full decoder versus restricted decoder

The full block-wise decoder recovers all 435 tested two-Majorana errors (`100%`) and 14,190 of 27,405 tested four-Majorana errors (`51.8%`). The restricted weight-`≤2` decoder recovers 3,390 of 27,405 four-Majorana errors (`12.4%`). For the 10% early-readout case, the full decoder gives `f = 0.421126`, compared with `0.260395` for the restricted decoder.

## 7. Limitations and future work

The report identifies the following limitations and extensions:

- **Bit-flip vulnerability:** Bulk `X` and `Y` faults do not have the two-Majorana structure handled by this decoder and are not corrected in general.
- **Scaling:** The Shor-style code's correction capacity grows more slowly than the expected error load, so the scheme does not provide a constant asymptotic threshold for arbitrarily long chains at fixed per-spin noise rate.
- **Full-chain geometry:** The current numerical study uses `M = N = 15`. Genuine endpoint transfer through additional uninitialised spins requires the fixed-parity 18-qubit construction with three 6-qubit inner blocks.
- **Sampling resolution:** Continuous-noise estimates use 120 trajectories per grid point and a nine-point noise-rate grid. Larger ensembles and a finer grid would reduce statistical and interpolation uncertainty.

Suggested next steps are to investigate a surface-code replacement with a decoder suited to correlated fermionic errors, simulate the `M < N` endpoint-transfer geometry using the 18-qubit fixed-parity code, refine the noise-rate sweeps, and combine dephasing, timing jitter, and coupling disorder in unified simulations.

## 8. Running the code

The accompanying project report documents the numerical algorithms, experiment settings, and random seeds, but it does **not** specify the source-code language, package versions, repository file layout, or a command-line entry point. Consequently, this README does not invent installation commands or a run command. Add those details here once the implementation repository and its environment files are available.

For reproducible comparisons, retain the experiment parameters and random seeds listed in [Experiments and reproducibility parameters](#5-experiments-and-reproducibility-parameters).

## References

1. A. Kay, “Quantum error correction for state transfer in noisy spin chains,” *Physical Review A* **93**, 042320 (2016). [arXiv:1507.06139](https://arxiv.org/abs/1507.06139).
2. S. Bose, “Quantum communication through an unmodulated spin chain,” *Physical Review Letters* **91**, 207901 (2003).
3. M. Christandl, N. Datta, A. Ekert, and A. J. Landahl, “Perfect state transfer in quantum spin networks,” *Physical Review Letters* **92**, 187902 (2004).
4. A. R. Calderbank and P. W. Shor, “Good quantum error-correcting codes exist,” *Physical Review A* **54**, 1098 (1996).
5. A. M. Steane, “Error correcting codes in quantum theory,” *Physical Review Letters* **77**, 793 (1996).
6. R. Horodecki, M. Horodecki, and P. Horodecki, “General teleportation channel, singlet fraction, and quasidistillation,” *Physical Review A* **60**, 1888 (1999).
7. G. Vidal and R. F. Werner, “Computable measure of entanglement,” *Physical Review A* **65**, 032314 (2002).

## Project information

**Author:** Ayush Anand  
**Supervisor:** Dr. Sunil Kumar Mishra, Associate Professor  
**Department:** Department of Physics, IIT (BHU), Varanasi  
**Project report date:** November 21, 2026
````[cite: 1, 2]
