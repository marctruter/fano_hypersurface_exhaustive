# Terminal Fano 4-fold Hypersurfaces

**Source code and data for *Terminal Fano 4-fold Hypersurfaces* (paper in preparation).**

We study terminal Fano fourfold hypersurfaces of index one,

$$
X_d\subset\mathbb{P}(a_1,\ldots,a_6),\qquad d=\sum_{i=1}^{6}a_i-1.
$$

We perform an **exhaustive computational search for equation degrees $d\leq 200$** under the local hypotheses stated in the author's doctoral thesis [7], extending the known quasismooth classification to nonquasismooth families. Checking terminality for these families requires analysing singularities beyond cyclic quotient singularities, including hyperquotient singularities. The accompanying code and data document the search and its certification results.

## Main results

- **84,703 terminal families** with equation degree $d\leq 200$, comprising **77,357 nonquasismooth** and **7,346 quasismooth** families.
- The **7,346 quasismooth families** agree exactly with the reference classification in this degree range.
- Of the **77,387 nonquasismooth candidates** that passed the preliminary screen, full certification confirmed **77,357** as terminal (**99.96%**) and classified the remaining **30** as non-terminal.

The tabulated classification includes weight vectors and singularity data and is [archived on Zenodo](https://doi.org/10.5281/zenodo.23836799) [3]. The terminality criteria and methods for analysing hyperquotient singularities are developed in the author's doctoral thesis [7]. The forthcoming paper [5] will also present the exhaustive search and classification results.

## Repository structure

```text
code/                              Exhaustive-search and analysis scripts/notebooks

data/
  quasismooth/
    quasismooth_terminal.csv       Reference quasismooth classification
  certification/
    certification_short.csv        Six weights per row (no header)
    certification_short.pkl        Degree and weight records
    certification_medium.pkl       Condensed singularity records
    certification_long.pkl         Detailed certification records
    certification_raw.pkl          Raw records and certification outcomes

figures/                           Figures associated with the analysis
LICENSE                            MIT license
README.md
```

## Classification and certification data

### Exhaustive-search certification datasets

The files in [`data/certification/`](data/certification/) contain the records from the exhaustive search and terminality analysis for $d\leq 200$. The processed datasets describe the certified terminal families. The raw dataset retains the outcomes of the terminality tests.

| File | Description |
| --- | --- |
| [`certification_short.csv`](data/certification/certification_short.csv) | Six weights $a_1,\ldots,a_6$ per row, with **no header** |
| [`certification_short.pkl`](data/certification/certification_short.pkl) | Equation degree and six ambient weights |
| [`certification_medium.pkl`](data/certification/certification_medium.pkl) | Condensed singularity data for the certified terminal families |
| [`certification_long.pkl`](data/certification/certification_long.pkl) | Detailed singularity and certification records |
| [`certification_raw.pkl`](data/certification/certification_raw.pkl) | Raw records and terminality-test outcomes |

The short CSV contains one row per weight vector. For example, the row

```csv
1,1,5,25,37,68
```

represents the hypersurface $X_{136}\subset\mathbb{P}(1,1,5,25,37,68)$, with equation degree $d=\sum_i a_i-1$. The `.pkl` files are Python pickle files for use with the scripts and notebooks in [`code/`](code/).

### Exhaustive classification on Zenodo

**[Classification of Terminal Fano 4-Fold Hypersurfaces in Weighted Projective Space of Index 1 up to Degree 200](https://doi.org/10.5281/zenodo.23836799)** [3]  
**DOI** [10.5281/zenodo.23836799](https://doi.org/10.5281/zenodo.23836799)

The SQL archive, `terminal_fano_4fold_index1_200.sql`, contains the table `terminal_fano_4fold_index1_200`. It records the equation degree and individual weights, canonical class, point and curve singularity baskets organised by type, basket sizes, and smoothness, quasismoothness, terminality and canonicality indicators.

For an index-one family, the anticanonical volume is

$$
(-K_X)^4=\frac{d}{a_1a_2a_3a_4a_5a_6}.
$$

In the SQL data, `Degree` stores the exact rational volume and `Degree_dec` its decimal approximation.

After downloading the SQL file, import it using the `sqlite3` command-line tool.

```bash
sqlite3 terminal_fano_4fold_index1_200.db ".read terminal_fano_4fold_index1_200.sql"
```

The following query retrieves all recorded nonquasismooth families of equation degree $200$.

```sql
SELECT *
FROM terminal_fano_4fold_index1_200
WHERE Equation_degree = 200 AND IsQsmooth = 0;
```

### Quasismooth reference classification

[`data/quasismooth/quasismooth_terminal.csv`](data/quasismooth/quasismooth_terminal.csv) contains the reference classification of quasismooth terminal Fano fourfold hypersurfaces of index one. Its sources are the [Graded Ring Database (GRDB)](https://www.grdb.co.uk/) [2] and the classification by Gavin Brown and Alexander M. Kasprzyk [1].

## Reproducing the computations

1. Clone the repository.

   ```bash
   git clone https://github.com/marctruter/fano_hypersurface_exhaustive.git
   cd fano_hypersurface_exhaustive
   ```

2. Set up a Python environment with the packages imported by the relevant scripts and notebooks in [`code/`](code/).
3. Run the relevant scripts or notebooks, checking their expected working directory and relative data paths before execution.

## Companion repository

The companion repository, [*Terminal Fano 4-fold Hypersurfaces via Deep Reinforcement Learning*](https://github.com/marctruter/fano_hypersurface_deep), uses heuristic searches to find terminal Fano fourfold hypersurfaces, including **47,036 nonquasismooth terminal families** with $d>200$. The associated paper [6] is available as [arXiv:2603.15437](https://arxiv.org/abs/2603.15437), and the [sporadic classification dataset](https://doi.org/10.5281/zenodo.23837633) [4] is archived separately on Zenodo.

## Citation

If you use the exhaustive-search code or classification data, please cite the Zenodo classification dataset [3] and the associated mathematical work [5]. The methods for certifying terminality are developed in the author's doctoral thesis [7].

If you use results from the companion heuristic-search project, please cite its paper [6] and sporadic dataset [4]. If you use the reference quasismooth classification, please also cite Brown–Kasprzyk [1] and the GRDB [2].

## References

[1] Gavin Brown and Alexander Kasprzyk, *Four-dimensional projective orbifold hypersurfaces*, *Experimental Mathematics* **25** (2016), no. 2, 176–193. https://doi.org/10.1080/10586458.2015.1054054.

[2] Gavin Brown and Alexander Kasprzyk, [Graded Ring Database](https://www.grdb.co.uk/).

[3] Marc Truter, *Classification of Terminal Fano 4-Fold Hypersurfaces in Weighted Projective Space of Index 1 up to Degree 200*, version 1.0 [Data set], Zenodo (2026). https://doi.org/10.5281/zenodo.23836799.

[4] Marc Truter, *Sporadic List of Terminal Fano 4-Fold Hypersurfaces in Weighted Projective Space of Index 1* [Data set], Zenodo (2026). https://doi.org/10.5281/zenodo.23837633.

[5] Marc Truter, *Terminal Fano 4-fold Hypersurfaces*, in preparation.

[6] Marc Truter, *Terminal Fano 4-fold Hypersurfaces via Deep Reinforcement Learning*, [arXiv:2603.15437](https://arxiv.org/abs/2603.15437) (2026).

[7] Marc Truter, *Terminal Hypersurfaces in Weighted Projective Spaces*, PhD thesis, University of Warwick.

## Acknowledgements

This work was supported by the UK Engineering and Physical Sciences Research Council (EPSRC) under grant number EP/W523793/1.

## License

The source code is released under the [MIT license](LICENSE).
