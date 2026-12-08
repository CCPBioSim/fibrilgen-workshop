# FibrilGen

`FibrilGen` is a Python library for bottom-up construction of various cross-beta structures using user-initiated parameters. These structures can be built to fit experimental observations (e.g., cryo-EM or ssNMR data) or be fully hypothetical. A FibrilGen/MD workflow can screen geometrically feasible and energetically favourable cross-beta structures.

In this workshop, we will use a Jupyter notebook to demonstrate FibrilGen building cross-beta structures. Note that FibrilGen conducts geometry searches to assemble compact cross-beta structures. Neighbouring peptides are kept within the nonbonding interaction cutoff to allow further energy-based optimisations and hypothesise cross-beta structures.


| Content | Links | Data |
| --- | --- | --- |
| Build a beta-strand| [build_a_b_strand.ipynb](build_a_b_strand.ipynb) | [data_b_strands](data_b_strands)  |
| Build a bilayer structure| [build_a_bilayer.ipynb](build_a_bilayer.ipynb)  | [data_bilayers](data_bilayers) |
| Build a fibril structure| [build_a_fibril.ipynb](build_a_fibril.ipynb) | [data_fibrils](data_fibrils) |


For first-time users, try building example [peptide molecules](data_b_strands/ref), [bilayer structures](data_bilayers/ref), and [fibril structures](data_fibrils/ref). You can find reference codes inside the folders. After that, feel free to use your own peptide molecule and bilayer structure to construct cross-beta fibril structures.

## Resources
Please explore the websites to learn more about FibrilGen. FibrilGen reference API is available at this [page](https://chaoyuyang0.github.io/fibrilgen-docs/). The latest FibrilGen version, FibrilGen-v1, is available at this [GitHub repository](https://github.com/ChaoYuYang0/FibrilGen-v1).

## Author
Chao-Yu Yang
