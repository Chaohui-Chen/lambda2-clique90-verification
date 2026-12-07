# Computations for Propositions 2.7 and 2.8

Supplement to *Characterization of graphs with second largest eigenvalue at most 1 and clique number at least 90* by Chaohui Chen, Hangxi Cha and Haiying Shan.

## Proposition 2.7

`L2C90.ipynb` enumerates the minimal forbidden marked graphs up to marking-preserving isomorphism. By Theorem 2.6, each such graph has at most ten vertices. The numbers of classes of orders 3 through 10 are 4, 9, 14, 18, 22, 75, 323 and 1,413, respectively. There are 1,878 classes in total. All vertices are marked in 1,812 classes, and the remaining 66 have at least one unmarked vertex.

`D.txt` contains one representative per line. Each line gives the marking followed by the graph6 encoding of the underlying graph $H$. Entries are numbered from 1.

## Proposition 2.8

For each representative $(H,\boldsymbol b)$, let $M=\widehat A(H,\boldsymbol b)+2I$. We solve $M\boldsymbol x=\boldsymbol b$ over the rationals and determine whether $2\boldsymbol b^{\mathsf T}\boldsymbol x\le -67$. Only entry 792 satisfies the inequality. It represents $(H^*,\boldsymbol 1)$, where $H^*=K_1\vee(K_6\cup K_2\cup K_1)$, and the value is $-84$.

## Running the notebook

Place `L2C90.ipynb` and `D.txt` in the same folder. Open the notebook in Jupyter with a Python 3.10 or later kernel and run all cells. The computations use the Python standard library. The saved outputs can also be read directly.

By default, `RUN_FULL_ENUMERATION = True` regenerates the catalogue in `results/D_recomputed.txt` and compares it with `D.txt`. Setting `RUN_FULL_ENUMERATION = False` reads and verifies the supplied entries, counts the classes by order and evaluates the inequality for each representative.
