## qcdata.view

Tools for visualizing qcdata objects in Jupyter Notebooks.

**Design Decisions**

- The view function is the top-level method for viewing all qcdata objects. It can accept one or many objects and will determine the appropriate viewer to use.
- All functions that begin with "generate" will return a string of HTML. If users want to use this HTML to create a custom view, they can do so. If they want to display the HTML in a Jupyter Notebook, they can call display(HTML(html\_string)) after importing `from IPython.display import HTML, display`.
- The basic layout for viewing outputs (all ProgramOutput objects) is a table of basic parameters followed by a structure viewer and results table or plot. Nested program specifications add recursive subprogram details. ---------------------------------------------------------------------------- | Structure | Success | Calculation Type | Program | Model | Keywords | ---------------------------------------------------------------------------- | | | | Structure Viewer (Optional) | Data Table or Plot | | | | ----------------------------------------------------------------------------

### DEFAULT\_WIDTH

```python
DEFAULT_WIDTH: int = 600
```

The default width of the viewer in pixels.

### DEFAULT\_HEIGHT

```python
DEFAULT_HEIGHT: int = 450
```

The default height of the viewer in pixels.

### view

```python
view(*objs: ProgramOutput | Frame | Structure | list[Structure], **kwargs: Any) -> None
```

Display any qcdata objects in a Jupyter Notebook.

This is the top-level viewing function and should be the only one needed to view any qcdata object.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `*objs` | `ProgramOutput \| Frame \| Structure \| list[Structure]` | The ProgramOutput, Frame, or Structure objects to view. May pass one or more objects or one or more lists of Structure objects. A Frame (a step of an optimization or a point of a path) shows its structure. | `()` |
| `**kwargs` | `Any` | Additional keyword arguments to pass to the viewer functions. | `{}` |

Returns:

| Type | Description |
| --- | --- |
| `None` | None. Displays the qcdata objects in the Jupyter Notebook. |

### program\_outputs

```python
program_outputs(*results: ProgramOutput[Inputs, Data], animate: bool = True, struct_viewer: bool = True, conformer_rmsd_threshold: float | None = None, conformer_rmsd_backend: str = 'rdkit', conformer_rmsd_kwargs: dict | None = None, **kwargs: Any) -> None
```

Display one or many ProgramOutput objects.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `*results` | `ProgramOutput[Inputs, Data]` | The ProgramOutput objects to display. | `()` |
| `animate` | `bool` | Whether to animate the structure if it is an optimization. | `True` |
| `struct_viewer` | `bool` | Whether to display the structure viewer. | `True` |
| `conformer_rmsd_threshold` | `float \| None` | The RMSD threshold in Bohr below which conformers are considered duplicates and hidden. If None (default), all conformers are shown. | `None` |
| `conformer_rmsd_backend` | `str` | The qcinf backend used to compute conformer RMSDs when filtering. Only used if conformer\_rmsd\_threshold is set. | `'rdkit'` |
| `conformer_rmsd_kwargs` | `dict \| None` | Additional keyword arguments to pass to the conformer RMSD filtering function. | `None` |
| `**kwargs` | `Any` | Additional keyword arguments to pass to the viewer functions. | `{}` |

Returns:

| Type | Description |
| --- | --- |
| `None` | None. Displays the ProgramOutput objects in the Jupyter Notebook. |

### structures

```python
structures(*structs: Structure | list[Structure], **kwargs: Any) -> None
```

Display one or many Structure objects.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `*structs` | `Structure \| list[Structure]` | The Structure objects or list of objects to display. If a list is passed the structures will be animated. | `()` |
| `**kwargs` | `Any` | Additional keyword arguments to pass to the viewer functions. | `{}` |

Returns:

| Type | Description |
| --- | --- |
| `None` | None. Displays the structures in the Jupyter Notebook. |

### generate\_structure\_viewer\_html

```python
generate_structure_viewer_html(*structs: Structure | list[Structure], width: int | None = None, height: int | None = None, titles: list[str] | None = None, subtitles: list[str] | None = None, titles_extra: list[str] | None = None, subtitles_extra: list[str] | None = None, distances: list[tuple[int, int]] | None = None, length_unit: LengthUnit = BOHR, style: dict | None = None, show_indices: bool = False, same_viewer: bool = False, view_2d: bool = False, interval: int = 100) -> str
```

Generate the core HTML viewer for one or more Structures.

Structures are rendered in 3D with py3Dmol or as 2D PNG images. These keywords may be passed to high level viewer functions.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `structs` | `Structure \| list[Structure]` | The Structure or list of Structures to visualize. | `()` |
| `width` | `int \| None` | The width of the viewer in pixels. Defaults to 600. | `None` |
| `height` | `int \| None` | The height of the viewer in pixels. Defaults to 450. | `None` |
| `titles` | `list[str] \| None` | The titles to display above the viewer. Will default to the Structure name if not provided. | `None` |
| `subtitles` | `list[str] \| None` | The subtitles to display below the viewer. | `None` |
| `titles_extra` | `list[str] \| None` | Extra text to display after the title. This is useful for adding additional context to a default title. | `None` |
| `subtitles_extra` | `list[str] \| None` | Extra text to display after the subtitle. Useful for adding text after an autogenerated subtitle such as relative energy. | `None` |
| `distances` | `list[tuple[int, int]] \| None` | A list of tuples of atom indices to display distances between. | `None` |
| `length_unit` | `LengthUnit` | The units to display the distances in. Defaults to bohr. May pass 'angstrom' to display in angstroms. | `BOHR` |
| `style` | `dict \| None` | A dictionary of styles to apply to the viewer (for py3Dmol). Should be a dictionary for AtomStyleSpec [https://3dmol.org/doc/AtomStyleSpec.html](<https://3dmol.org/doc/AtomStyleSpec.html>) | `None` |
| `show_indices` | `bool` | Whether to show the atom indices in the viewer. | `False` |
| `same_viewer` | `bool` | Whether to overlay all structures in a single py3Dmol viewer instead of a two-column grid of viewers. Ignored when view\_2d is True. | `False` |
| `view_2d` | `bool` | Whether to display the structure in 2D (PNG images). | `False` |
| `interval` | `int` | The interval in milliseconds for the animation. | `100` |

Returns:

| Name | Type | Description |
| --- | --- | --- |
| `str` | `str` | The HTML string for the viewer. |

Raises:

| Type | Description |
| --- | --- |
| `ValueError` | If a list of Structures is passed and view\_2d is True. |

### generate\_output\_table

```python
generate_output_table(*results: ProgramOutput) -> str
```

Generate an HTML table displaying the basic parameters for ProgramOutput objects.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `*results` | `ProgramOutput` | The ProgramOutput objects to display. | `()` |

Returns:

| Name | Type | Description |
| --- | --- | --- |
| `str` | `str` | A string of HTML displaying the ProgramOutput objects in a table. |

### generate\_optimization\_plot

```python
generate_optimization_plot(prog_output: ProgramOutput, figsize: tuple[float, float] = (6.4, 4.8), grid: bool = True) -> str
```

Generate a plot of the energy optimization by cycle for a single ProgramOutput.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `prog_output` | `ProgramOutput` | The ProgramOutput to generate the plot for. | *required* |
| `figsize` | `tuple[float, float]` | The size of the figure in inches. | `(6.4, 4.8)` |
| `grid` | `bool` | Whether to display grid lines on the plot. | `True` |

Returns:

| Name | Type | Description |
| --- | --- | --- |
| `str` | `str` | A string of HTML displaying the plot as a png image encoded in base64. |

### generate\_data\_table

```python
generate_data_table(data: FileData) -> str
```

Generate an HTML table displaying the results.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `data` | `FileData` | The Data object to display. | *required* |

Returns:

| Name | Type | Description |
| --- | --- | --- |
| `str` | `str` | A string of HTML displaying the results in a table. |
