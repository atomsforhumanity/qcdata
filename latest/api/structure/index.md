# Structure & Identifiers

A `Structure` is the core `qcdata` object for representing a molecule or molecular super structure in 3D space. `Structure` objects can be created directly from `symbol` and `geometry` information (geometry must be in `Bohr`), from `xyz` files, or opened from `Structure` objects previously saved to disk. `with_geometry(positions)` returns a validated copy at new positions, the way to [make an input at a new geometry](<https://qcdata.docs.afh.org/0.24/api/inputs/index.md#an-input-at-a-new-geometry>).

## qcdata.Structure

A molecular structure: atoms, Cartesian coordinates, charge, and multiplicity.

Optionally carries identifiers such as name and SMILES and explicit bond connectivity.

Attributes:

| Name | Type | Description |
| --- | --- | --- |
| `symbols` | `list[str]` | The atomic symbols of the structure. |
| `geometry` | `SerializableMatrix` | The geometry of the structure in Cartesian coordinates. Units are Bohr (AU). |
| `identifiers` | `Identifiers` | Identifiers for the structure such as name, smiles, etc. |
| `charge` | `int` | The molecular charge. |
| `multiplicity` | `int` | The molecular multiplicity. |
| `connectivity` | `list[tuple[int, int, float]]` | Explicit description of the bonds between atoms. Each tuple contains the indices of the atoms in the bond and the order of the bond. E.g., `[(0, 1, 1.0), (1, 2, 2.0)]` indicates a single bond between atoms 0 and 1 and a double bond between atoms 1 and 2. |
| `extras` | `Dict[str, Any]` | Additional information to bundle with the object. Use for schema development and scratch space. |
| `ids` | `Identifiers` | `@property` Shortcut to access identifiers. |
| `geometry_angstrom` | `ndarray` | `@property` The geometry of the structure in Angstrom. |
| `atomic_numbers` | `list[int]` | `@property` The atomic numbers of the atoms in the structure. |
| `formula` | `str` | `@property` The molecular formula of the structure using the Hill System. |

### from\_xyz

```python
from_xyz(xyz_str: str, *, charge: int | None = None, multiplicity: int | None = None) -> Self
```

Create a Structure from an XYZ file or string.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `xyz_str` | `str` | The XYZ string. | *required* |
| `charge` | `int \| None` | The molecular charge of the structure. If not provided, will read from the XYZ string if set or default to 0. | `None` |
| `multiplicity` | `int \| None` | The molecular multiplicity of the structure. If not provided, will read from the XYZ string if set or default to 1. | `None` |

> [!NOTE]
>
> Will read qcdata data such as `charge` and `multiplicity` from the comments line with a `qcdata_key=value` format (if it is present). Also will read in qcdata\_\_identifiers\_\* keys and additional non-qcdata comments.

> [!NOTE]
>
> **Example**
>
> ```python
> struct = Structure.from_xyz(xyz_str)
> ```

### to\_xyz

```python
to_xyz(precision: int = 17) -> str
```

Return an xyz string representation of the structure.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `precision` | `int` | The number of decimal places to include in the xyz file. Default 17 which captures all precision of float64. | `17` |

**Notes**

Will add qcdata data such as charge and multiplicity to the comments line with a `qcdata_key=value` format.

### with\_geometry

```python
with_geometry(geometry: Any) -> Self
```

Return a validated copy at new positions.

The copy has the same atoms, charge, multiplicity, connectivity, identifiers and extras. It is the way to make an input at a new geometry:

```python
moved = ProgramInput.from_spec(inp, inp.structure.with_geometry(positions))
```

`ProgramInput.from_spec` keeps the specification (program, model, keywords, subprograms, files) and leaves out `given`, whose results belong to the old geometry; pass `structures=inp.structures` to keep the other roles.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `geometry` | `Any` | The new positions in bohr, n\_atoms x 3 (or flat). | *required* |

Returns:

| Type | Description |
| --- | --- |
| `Self` | The structure at the new positions. |

Raises:

| Type | Description |
| --- | --- |
| `ValidationError` | The positions do not fit the atoms. |

### distance

```python
distance(i: int, j: int, units: LengthUnit = BOHR) -> float
```

Calculate the distance between two atoms.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `i` | `int` | The index of the first atom. | *required* |
| `j` | `int` | The index of the second atom. | *required* |
| `units` | `LengthUnit` | The units to return the distance in. Defaults to "bohr". May be "bohr" or "angstrom". | `BOHR` |

Returns:

| Type | Description |
| --- | --- |
| `float` | The distance between the atoms in units (Bohr or Angstrom). |

> [!NOTE]
>
> **Example**
>
> ```python
> struct.distance(0, 1)
> 1.34
> ```

### add\_identifiers

```python
add_identifiers(**identifiers: str | None) -> None
```

Add an identifier to the structure.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `identifiers` | `str \| None` | The identifiers to add to the structure. | `{}` |

> [!NOTE]
>
> **Example**
>
> ```python
> struct.add_identifiers(name="water")
> struct.ids.name
> 'water'
> ```
>
> ```python
> struct.add_identifier(smiles="CCO")
> struct.ids.smiles
> 'CCO'
> ```

## qcdata.Identifiers

Structure identifiers.

Attributes:

| Name | Type | Description |
| --- | --- | --- |
| `name` | `str \| None` | A human-readable, common name for the structure. |
| `name_IUPAC` | `str \| None` | The IUPAC name of the structure. |
| `smiles` | `str \| None` | The SMILES representation of the structure. |
| `canonical_smiles` | `str \| None` | The canonical SMILES representation of the structure. |
| `canonical_smiles_program` | `str \| None` | The program used to generate the canonical SMILES. |
| `canonical_explicit_hydrogen_smiles` | `str \| None` | The canonical explicit hydrogen SMILES representation of the structure. |
| `canonical_isomeric_smiles` | `str \| None` | The canonical isomeric SMILES representation of the structure. |
| `canonical_isomeric_explicit_hydrogen_smiles` | `str \| None` | The canonical isomeric explicit hydrogen SMILES representation of the structure. |
| `canonical_isomeric_explicit_hydrogen_mapped_smiles` | `str \| None` | The canonical isomeric explicit hydrogen mapped SMILES representation of the structure. |
| `inchi` | `str \| None` | The InChI representation of the structure. |
| `inchikey` | `str \| None` | The InChIKey representation of the structure. |
| `pubchem_cid` | `str \| None` | The PubChem Compound ID of the structure. |
| `pubchem_sid` | `str \| None` | The PubChem Substance ID of the structure. |
| `pubchem_conformerid` | `str \| None` | The PubChem Conformer ID of the structure. |
| `extras` | `Dict[str, Any]` | Additional information to bundle with the object. Use for schema development and scratch space. |

Use `identifiers=` to set identifiers and `.ids` as a read-only shortcut. The former `ids=` constructor argument, `Molecule` alias, and deprecated SMILES helper have been removed. Use qcinf for SMILES conversion.
