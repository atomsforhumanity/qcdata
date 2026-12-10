## Easily view and interact with any structure

```python
from qcdata import Structure, view

# Defaults changed just to fit within narrow documentation layout
view.DEFAULT_WIDTH = 400
view.DEFAULT_HEIGHT = 300
```

```python
caffeine = Structure.from_smiles('CN1C=NC2=C1C(=O)N(C(=O)N2C)C')
view.view(caffeine)
```

3Dmol.js failed to load for some reason. Please check your browser console for error messages.

## Pass any number of objects (of any type) to view

```python
serotonin = Structure.from_smiles("C1=CC2=C(C=C1O)C(=CN2)CCN")
dopamine = Structure.from_smiles("NCCc1cc(O)c(O)cc1")
view.view(serotonin, dopamine)
```

3Dmol.js failed to load for some reason. Please check your browser console for error messages.

## Titles are generated automatically from identifier information

```python
serotonin.add_identifiers({"name": "Serotonin"})
dopamine.add_identifiers({"name": "Dopamine"})
view.view(serotonin, dopamine)
```

3Dmol.js failed to load for some reason. Please check your browser console for error messages.

## Or manually add titles or subtitles

```python
epinephrine = Structure.from_smiles("CNC[C@H](O)c1ccc(O)c(O)c1")
glutamate = Structure.from_smiles("C(CC(=O)O)[C@@H](C(=O)[O-])N")
view.view(
    epinephrine,
    glutamate,
    titles=["Good morning ☀️", "Glutamate 🧪"],
    subtitles=["", f"Charge: {glutamate.charge} Multiplicity: {glutamate.multiplicity}"],
)
```

3Dmol.js failed to load for some reason. Please check your browser console for error messages.

## Show Atom Indices (Zero Indexed)

```python
view.view(
    epinephrine, 
    titles=["Epinephrine"], 
    show_indices=True
)
```

3Dmol.js failed to load for some reason. Please check your browser console for error messages.

## Measure Distances Between Atoms

```python
view.view(
    epinephrine, 
    titles=["Epinephrine"], 
    distances=[(17,25), (20, 21)], 
    length_unit="angstrom"
)
```

3Dmol.js failed to load for some reason. Please check your browser console for error messages.
