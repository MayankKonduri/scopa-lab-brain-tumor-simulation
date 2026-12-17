# Brain Tumor Growth Simulation

**Teaching a neural network to work out how fast a brain tumor is spreading.**

A scan shows what a tumor looks like today, but not how quickly its cells are spreading. In this project, a computer model grows thousands of simulated tumors, each spreading at a different speed. A small neural network then learns to look at the finished tumor and work back to the speed that produced it.

I did this research with Prof. Andreas Mang in the SCOPA Lab at the University of Houston. We made posters of it for SIAM meetings in 2024 and 2025.

![The long-term goal: start from a patient's brain scans, map the tumor, and find the settings that make a simulated tumor match it](docs/overview.jpg)

## What we found

- **It works well on clean data.** The network's answers were very close to the true spreading speed. They got less accurate as we added more noise to the data (2024).
- **Adding physics to the training helps, but it's slow.** When estimating how fast a tumor grows, it cut the average error from 0.070 to 0.047, but training took about 43 times longer (2025).

These are early results. The code uses only simulated tumors, not patient data. The brain scans above are an illustration from our 2025 poster.

## How it works

1. **Simulate.** A math model grows 10,000 tumors, each with its own spreading speed.
2. **Train.** The network sees the finished tumors along with the speeds that made them.
3. **Test.** It gets tumors it hasn't seen and has to work out their speeds.

## Posters

| SIAM 2025 | SIAM 2024 |
|---|---|
| <a href="docs/poster-2025.pdf"><img src="docs/poster-2025.jpg" width="420" alt="Poster: Model-Constrained Deep Learning for Parameter Estimation in Semi-Linear Parabolic PDEs"></a> | <a href="docs/poster-2024.png"><img src="docs/poster-2024.png" width="350" alt="Poster: DNNs for Parameter Identification in Semi-Linear Parabolic PDEs"></a> |
| [Open the PDF](docs/poster-2025.pdf) | [Open the picture](docs/poster-2024.png) |

## Run it

You need Python 3.11 or newer.

```bash
git clone https://github.com/MayankKonduri/scopa-lab-brain-tumor-simulation.git
cd scopa-lab-brain-tumor-simulation
pip install numpy scipy matplotlib tensorflow
```

The main program tests itself on noisy data, which you need to make first. Open `genNNNoisyData.py`, change `delta = 0.1` to `delta = 0.01`, and then run:

```bash
python genNNNoisyData.py   # takes a few minutes
python run_DNN.py          # trains the network and shows how well it did
```

This is the simpler, one-dimensional version of the project. The two-dimensional code behind the 2025 poster isn't included.

Want the math and technical details? See [How it works](docs/HOW_IT_WORKS.md).

## Thanks

To Prof. Andreas Mang, who supervised this work. It was funded by NSF CAREER Award #2145845.
