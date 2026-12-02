# SMPE

## Week 2

This folder contains the homework for Week 2, including:

- `exo5_en.ipynb`: Jupyter Notebook for Exercise 5 (Challenger).
- `shuttle.csv`: Dataset used in the exercise.
- `report_exo5_en.md`: Report discussing the Challenger exercise.
- `figure_analysis.pdf`: Critical analysis of figures and proposed improvements.

## Quicksort

Homework on the Parallel Quicksort project (folder `ParallelQuicksort/`): re-run a colleague's multithreaded quicksort, improve the experimental design (sizes, repetitions, order), repeat it on other machines, and make better figures and analysis with `ggplot2`.

* `ParallelQuicksortNote.md`: Laboratory notebook. It covers the setup, the weaknesses of the original design, seven modified experiments, a comparison on three computers, the improved analysis and the conclusion.
* `analysis.ipynb`: Jupyter notebook with all the analysis: R code, figures and explanations.
* `liya_2026-11-10-DataFromTomCode/`: Tom's code and benchmark script run on my laptop.
* `verona_2026-11-10-DatafromOther/`: My code run on a friend's laptop.

The scripts and the raw data (`.txt`, `.csv`) are in my fork of the project: https://github.com/kaidiliya/M2R-ParallelQuicksort

The notebook reads the data with paths like `data/liya_2026-11-04`.

Teammate: Tom Laucournet's repository: https://github.com/tomlcn/M2R-ParallelQuicksort

Main result:
On Tom's laptop and on a friend's laptop, the parallel version is slower for small arrays and faster for big arrays (around 10,000,000 integers), so the size is important when designing the experiment.

On my laptop the parallel version was slower than the sequential one at every size tested, up to 100,000,000 integers. So the result also depends on the computer.

The extrapolation shows that on my laptop the parallel version would need an array much bigger than my memory to become faster.