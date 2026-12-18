# Notebook Execution Order

## 1. Notebook 01 — Numerical Solver

No input data is required. Run the notebook to generate the finite-volume reference solutions. Extract `bfs_reference_database.npz` from the generated numerical results archive.

## 2. Notebook 02 — PINNs

Load the numerical reference database by setting:

```python
REFERENCE_FILE = Path("/content/bfs_reference_database.npz")
```

For the scalar conservation analysis, load the saved PINN model parameters by setting:

```python
WEIGHTS_PATH = Path("/content/BFS_PINN_results_final.zip")
```

## 3. Notebook 03 — FNOs

Load the same numerical reference database by setting:

```python
REFERENCE_FILE = Path("/content/bfs_reference_database.npz")
```

For the scalar conservation analysis, load the saved FNO model parameters by setting:

```python
WEIGHTS_PATH = Path("/content/BFS_FNO_results.zip")
```

## Notes

- Notebooks 02 and 03 can be run independently using the provided numerical reference database without rerunning Notebook 01.
- Some results archives uploaded to this repository have been renamed for convenience. Their names may differ from those specified in the notebooks.
- Update `REFERENCE_FILE` and `WEIGHTS_PATH` according to the downloaded file names and their locations in your working environment.
- Run the cells sequentially
