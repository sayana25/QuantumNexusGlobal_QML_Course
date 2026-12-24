# Quantum Machine Learning I and II

Lecture slides and notebooks for the Quantum Machine Learning sessions of the [QuantumXAI Winter School 2026](https://www.quantumnexusglobal.org/winter-school), organised by Quantum Nexus Global.

**Lecturer:** [Ayana Sarkar](https://ayanasarkar.com), Université de Sherbrooke

The two lectures introduce quantum machine learning through one problem, classifying labelled data. You will encode data into quantum states, train variational circuits, build quantum kernels, and then do the same on a simulated array of Rydberg atoms.

## Lectures

| Date | Lecture | Topics | Slides |
|---|---|---|---|
| 23 December 2026 | **QML I:** Foundations, Motivations, Methods and Challenges | Data encoding, variational classifiers, quantum kernels, barren plateaus, kernel concentration, noise | [Slides](QML_I_Foundations_Motivations_Methods_Challenges.pptx) |
| 28 December 2026 | **QML II:** Quantum Kernels, Quantum Neural Networks and Analog QML | Kernels in practice, data re-uploading, Rydberg blockade, analog kernels | [Slides](QML_II_Quantum_Kernels_QNNs_Analog_QML.pptx) |
| Extra | Noise, and digital versus analog quantum computing | Types of noise, mitigation, Rydberg noise, current hardware | [Slides](QML_Noise_and_Digital_vs_Analog.pptx) |

Both lecture decks end with a reference list.

## Notebooks

Work through them in this order.

| | Notebook | What you will do | Level | Time to run |
|---|---|---|---|---|
| 1 | [PennyLane basics](QML_PennyLane_Basics.ipynb) | Define qubits, gates and measurements, draw Bloch spheres, compare four data encodings, build an ansatz, train one qubit | Beginner | Under 1 minute |
| 2 | [Quantum kernels](QML_Quantum_Kernels_Concentration.ipynb) | Build a quantum kernel classifier, watch it concentrate, and repair it | Intermediate | Under 1 minute |
| 3 | [Quantum neural networks](QML_Quantum_Neural_Networks_Barren_Plateaus.ipynb) | Train a QNN, then see what causes barren plateaus and what helps | Intermediate | Under 1 minute |
| 4 | [Pulser analog demo](QML_Pulser_Analog_Demo.ipynb) | Simulate the Rydberg blockade, encode data in laser pulses, build a quantum kernel from six atoms, and add noise | Intermediate | About 7 minutes |

Times are for running every cell on an ordinary CPU. No GPU, quantum hardware or cloud account is needed. The outputs are saved in the notebooks, so you can also read them on GitHub without running anything.

**Before you start:** you need basic Python and linear algebra. Notebook 1 assumes no quantum computing or machine learning. Notebooks 2 and 3 assume you know the material in notebook 1.

## Setup

### On your computer

You need Python 3.11 or newer.

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

### In Google Colab

Open a notebook with one of these links:
[1. Basics](https://colab.research.google.com/github/YOUR-USERNAME/YOUR-REPO/blob/main/QML_PennyLane_Basics.ipynb) ·
[2. PennyLane demo](https://colab.research.google.com/github/YOUR-USERNAME/YOUR-REPO/blob/main/QML_PennyLane_Demo.ipynb) ·
[3. Pulser demo](https://colab.research.google.com/github/YOUR-USERNAME/YOUR-REPO/blob/main/QML_Pulser_Analog_Demo.ipynb)

Then run this in a new cell at the top:

```python
!pip install -q pennylane pulser scikit-learn matplotlib
```

### Versions and common problems

- All three notebooks were run from top to bottom on Python 3.13 with PennyLane 0.45.1 and Pulser 1.10.3. The two PennyLane notebooks also run on PennyLane 0.41.1.
- **`module 'pennylane' has no attribute 'set_shots'`**: `qml.set_shots` was added in PennyLane 0.42. Upgrade with `pip install -U pennylane`, or use the `with_shots` helper in notebook 1, which works on both older and newer versions.
- **A deprecation warning about shots in notebook 2, exercise 2**: setting `shots` in `qml.device` still works in PennyLane 0.45. In 0.42 or newer you can write `qml.set_shots(kernel_circuit, shots=100)` instead.

## Exercises

Each notebook ends with exercises or suggestions for going further. Notebook 1 includes solutions. The last suggestion in notebook 3, using the Rydberg kernel for regression, is the starting point of the internship project that follows the school.

## Further reading

**Start here**

- M. Schuld, [Supervised quantum machine learning models are kernel methods](https://arxiv.org/abs/2101.11020) (2021)
- M. Larocca et al., [Barren plateaus in variational quantum computing](https://arxiv.org/abs/2405.00781) (2024)
- J. Bowles, S. Ahmed and M. Schuld, [Better than classical? The subtle art of benchmarking quantum machine learning models](https://arxiv.org/abs/2403.07059) (2024)

**Research presented in the lectures**

- A. Sarkar, M. Schnee, S. Das Kallullathil, R. Radgohar, M. Fadaie, V. Drouin-Touchette and S. Kourtis, [Concentration-Free Quantum Kernel Learning in the Rydberg Blockade](https://arxiv.org/abs/2508.10819) (2025)
- J. Gince, J.-M. Pagé, M. Armenta, A. Sarkar and S. Kourtis, [Fermionic Machine Learning](https://arxiv.org/abs/2404.19032) (2024)
- J. Gince, A. Sarkar and S. Kourtis, [A fermionic framework for quantum machine learning benchmarks](https://arxiv.org/abs/2611.31458) (2026)

**Software:** [PennyLane](https://pennylane.ai) · [Pulser](https://docs.pasqal.com/pulser/) · [MatchCake](https://matchcake.github.io/MatchCake)

## License

- **Code** (the Jupyter notebooks and code examples) is released under the [MIT License](LICENSE).
- **Slides and written material** are released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

You are free to use, share and adapt this material, as long as you give credit. Figures credited to other sources remain under their original terms.

**Suggested credit:** Ayana, *Quantum Machine Learning Parts I and II*, Quantum Nexus Global Winter School 2026.

## Contact

Found a mistake or stuck on a cell? Open an issue in this repository, or get in touch through [ayanasarkar.com](https://ayanasarkar.com).
