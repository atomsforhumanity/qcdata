A quick overview of all possible views within `qcdata`.

```python
from qcdata import ProgramOutput, view

# Defaults changed just to fit the examples within the narrow documentation layout
view.DEFAULT_WIDTH = 400
view.DEFAULT_HEIGHT = 300

xtb_opt = ProgramOutput.open("U1-_180_mmff94s-opt-xtb.json")
terachem_opt = ProgramOutput.open("U1-_mmff94s_180-opt-terachem-thf.json")
crest_confsearch = ProgramOutput.open("U1-_confsearch-crest.json")
```

## Structure Views

### Basic Structure

Pass in a structure to visualize it. If `structure.ids.name` or `structure.ids.smiles` is set this will be used automatically for a title. Subtitles can be passed manually.

```python
view.view(
    xtb_opt.input_data.structure, 
    subtitles=["My Awesome Subtitle"]
)
```

3Dmol.js failed to load for some reason. Please check your browser console for error messages.

Pass `view_2d=True` for a 2D image of the molecule.

```python
view.view(
    xtb_opt.input_data.structure, 
    view_2d=True, 
    subtitles=["My Awesome Subtitle"]
)
```

## U1- 180

#### My Awesome Subtitle

### Multi-Structure

Pass multiple `Structure` objects to `view.view(...)` and it will create a grid of `Structure` objects. Pass `titles` and `subtitles` as desired. `show_indices=True` will display the indices for each atom.

```python
view.view(
    xtb_opt.input_data.structure, xtb_opt.results.final_structure, 
    titles=['Initial Structure', 'Final Structure'], 
    subtitles=["First Subtitle", "Second Subtitle"],
    show_indices=True,
)
```

3Dmol.js failed to load for some reason. Please check your browser console for error messages.

### Overlay Structures

Set `same_viewer=True` to overlay two (or more) `Structure` objects in the same viewer.

```python
view.view(
    xtb_opt.input_data.structure, xtb_opt.results.final_structure, 
    same_viewer=True,
    subtitles=["First and Last Structure"],
)
```

3Dmol.js failed to load for some reason. Please check your browser console for error messages.

### Animation

Pass one or more list of `Structure` objects to `view.view(...)` and each list will be animated. The `.results.structures` objects passed below are lists of `Structure`.

```python
view.view(
    xtb_opt.results.structures, terachem_opt.results.structures, 
    titles=['xtb Opt', 'TeraChem Opt'],
    subtitles=['Successful Trajectory', 'Failed Opt Trajectory'],
)
```

3Dmol.js failed to load for some reason. Please check your browser console for error messages.

## ProgramOutput Views

Simply pass any `ProgramOutput` object to `view.view(...)` to see a visualization of the results.

### Single Point Calculation

```python
view.view(
    xtb_opt.results.frames[0], 
    subtitles=["A Subtitle for the Structure"]
)
```

<table>         <tr>             <th>Structure</th>             <th>Success</th>             <th>Wall Time</th>             <th>Calculation Type</th>             <th>Program</th>             <th>Model</th>             <th>Keywords</th>     </tr>         <tr>             <td><table class="inner-table"><tr><td class="key">charge</td><td class="value">-1</td></tr><tr><td class="key">multiplicity</td><td class="value">1</td></tr><tr><td class="key">name</td><td class="value">U1- 180</td></tr></table></td>             <td style="color: green; font-weight: bold;">True</td>             <td> 00.09s</td>             <td>gradient</td>             <td>xtb 22.1</td>             <td><table class="inner-table"><tr><td class="key">method</td><td class="value">GFN2xTB</td></tr><tr><td class="key">basis</td><td class="value">None</td></tr></table></td>             <td><table class="inner-table"><tr><td class="key">solvent</td><td class="value">13</td></tr></table></td>         </tr></table>

3Dmol.js failed to load for some reason. Please check your browser console for error messages.

| Result | Value |
| --- | --- |
| energy | \-107.07214860598548 |
| gradient | \[\[5.94e-02 -6.73e-04 -1.02e-02\] \[1.54e-02 -1.44e-03 -1.14e-02\] \[2.13e-02 8.42e-04 1.78e-03\] ... \[-1.21e-03 7.30e-04 6.00e-03\] \[5.60e-03 -4.61e-04 -3.16e-03\] \[-2.50e-03 -7.75e-04 -5.17e-03\]\] |
| wavefunction | scf\_eigenvalues\_a=array(\[-8.78e-01, -8.76e-01, -8.76e-01, ..., 5.85e-01, 6.02e-01, 7.60e-01\]) |
| scf\_dipole\_moment | \[1.8777798514342063, -0.021687969861866857, -0.4637756180825757\] |

### Optimization

May pass `animate=False` if the animations are slowing down the browser.

```python
view.view(
    xtb_opt, 
    animate=True, 
    subtitles=["Some nice subtitle"], 
    titles_extra=["Optimization Trajectory"]
)
```

<table>         <tr>             <th>Structure</th>             <th>Success</th>             <th>Wall Time</th>             <th>Calculation Type</th>             <th>Program</th>             <th>Model</th>             <th>Keywords</th>              <th>Subprogram</th>             <th>Subprogram Model</th>             <th>Subprogram Keywords</th>         </tr>         <tr>             <td><table class="inner-table"><tr><td class="key">charge</td><td class="value">-1</td></tr><tr><td class="key">multiplicity</td><td class="value">1</td></tr><tr><td class="key">name</td><td class="value">U1- 180</td></tr></table></td>             <td style="color: green; font-weight: bold;">True</td>             <td> 33.29s</td>             <td>optimization</td>             <td>geometric 1.0.2</td>             <td></td>             <td><table class="inner-table"><tr><td class="key">transition</td><td class="value">False</td></tr></table></td>              <td>xtb</td>             <td>method='GFN2xTB'</td>             <td><table class="inner-table"><tr><td class="key">solvent</td><td class="value">13</td></tr></table></td>             </tr></table>

3Dmol.js failed to load for some reason. Please check your browser console for error messages.

Energy Optimization by Cycle

If you have too many molecule viewers or animations running and your browser is slowing down, pass `view_2d=True` to any view to substitute a static 2D molecule image.

```python
view.view(
    xtb_opt, 
    animate=False, 
    view_2d=True,
)
```

<table>         <tr>             <th>Structure</th>             <th>Success</th>             <th>Wall Time</th>             <th>Calculation Type</th>             <th>Program</th>             <th>Model</th>             <th>Keywords</th>              <th>Subprogram</th>             <th>Subprogram Model</th>             <th>Subprogram Keywords</th>         </tr>         <tr>             <td><table class="inner-table"><tr><td class="key">charge</td><td class="value">-1</td></tr><tr><td class="key">multiplicity</td><td class="value">1</td></tr><tr><td class="key">name</td><td class="value">U1- 180</td></tr></table></td>             <td style="color: green; font-weight: bold;">True</td>             <td> 33.29s</td>             <td>optimization</td>             <td>geometric 1.0.2</td>             <td></td>             <td><table class="inner-table"><tr><td class="key">transition</td><td class="value">False</td></tr></table></td>              <td>xtb</td>             <td>method='GFN2xTB'</td>             <td><table class="inner-table"><tr><td class="key">solvent</td><td class="value">13</td></tr></table></td>             </tr></table>

## U1- 180 (Final Structure)

####

Energy Optimization by Cycle

### Conformer Search

```python
view.view(crest_confsearch)
```

<table>         <tr>             <th>Structure</th>             <th>Success</th>             <th>Wall Time</th>             <th>Calculation Type</th>             <th>Program</th>             <th>Model</th>             <th>Keywords</th>     </tr>         <tr>             <td><table class="inner-table"><tr><td class="key">charge</td><td class="value">-1</td></tr><tr><td class="key">multiplicity</td><td class="value">1</td></tr><tr><td class="key">name</td><td class="value"></td></tr></table></td>             <td style="color: green; font-weight: bold;">True</td>             <td> 15m:23.10s</td>             <td>conformer_search</td>             <td>crest 3.0.1</td>             <td><table class="inner-table"><tr><td class="key">method</td><td class="value">gfn2</td></tr><tr><td class="key">basis</td><td class="value">None</td></tr></table></td>             <td><table class="inner-table"></table></td>         </tr></table>

3Dmol.js failed to load for some reason. Please check your browser console for error messages.
