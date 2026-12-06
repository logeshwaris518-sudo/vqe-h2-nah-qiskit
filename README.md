# VQE for Molecular Ground-State Energy Estimation

Estimates the ground-state energy of H₂ and NaH using the Variational
Quantum Eigensolver (VQE) on a noise-free simulator.

## Method
- Hamiltonian built with PySCF (STO-3G basis)
- Jordan-Wigner mapping to qubits
- UCCSD ansatz starting from the Hartree-Fock state
- COBYLA optimizer
- H₂: whole molecule, 4 qubits
- NaH: active space (2 electrons, 5 orbitals, inner core frozen), 10 qubits

## Results
| Molecule | VQE energy (Ha) | Check |
|---|---|---|
| H₂ | -1.137306 | Matches NIST CCCBDB (difference 3.5e-8 Ha) |
| NaH | -160.327886 | Estimate for the reduced model (no NIST value in this basis) |

### H₂: VQE vs NIST


### H₂: convergence


### NaH: convergence


## Tools
Python, Qiskit, Qiskit Nature, Qiskit Algorithms, PySCF, NumPy, Matplotlib

## Files
- `H2_NaH_VQE.ipynb`: VQE for H₂ (Code A) and NaH (Code B)

## Limitations
Simulator only (no noise), two molecules, one small basis set. The NaH
value is an estimate for the simplified model, not the exact energy of
the full molecule.

<img width="780" height="600" alt="H2" src="https://github.com/user-attachments/assets/a0d84515-ce47-4c05-9952-94432f1e4c34" />
<img width="900" height="700" alt="H2" src="https://github.com/user-attachments/assets/35118aac-e706-4327-9964-7df6583eeb10" />
<img width="900" height="700" alt="NaH" src="https://github.com/user-attachments/assets/9c5ea4a6-3f91-4ca0-b497-0e62044cc118" />
