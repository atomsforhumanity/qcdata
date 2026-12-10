# Session steps: requests, accuracy, failures

A session (qccompute's execution protocol) evaluates one molecule at many geometries. What one step asks for and how it fails are data, shared by every program: a `Request`, its `Accuracy` target, and `ProgramError`, the exception form of [`ErrorInfo`](<https://qcdata.docs.afh.org/0.24/api/outcome/index.md>). A step's result is a [`Frame`](<https://qcdata.docs.afh.org/0.24/api/data/index.md>). Lineages are any JSON value; programs key their histories by `lineage_key`. An input's own target, for `compute` and for requests that give none, is the shared keyword `accuracy` ([conventions](<https://qcdata.docs.afh.org/0.24/conventions/index.md#accuracy-targets>)), read with `Accuracy.from_keywords`.

## qcdata.Request

One step of a session: where to evaluate, what, and from which history.

Attributes:

| Name | Type | Description |
| --- | --- | --- |
| `positions` | `SerializableMatrix \| None` | Atomic positions (bohr), n\_atoms x 3, atoms as the session's input. None: the input's own geometry. |
| `calctype` | `CalcType \| None` | `energy`, `gradient` or `hessian`; None: the input's calctype. |
| `accuracy` | `Accuracy \| float \| None` | Target accuracy of this request (a bare number targets the calctype's highest derivative); it replaces the input's `accuracy` keyword for this request. None: the keyword's target, else the session's settings. |
| `lineage` | `Lineage` | The chain of steps this one continues. A session keeps warm-start and extrapolation history per lineage (keyed by `lineage_key`), so NEB images, IRC branches and parallel tasks each start from their own last success. None is the default lineage. |
| `outputs` | `frozenset[str]` | Optional outputs that do not change the surface but may cost extra. A name that fills a top-level `SinglePointData` field is that field's name (`dipole_moment`, `polarizability`); others name what they add (`ir`). The wavefunction's parts are `orbitals`, `overlap`, `hamiltonian` and `core_hamiltonian`; a program fills in what one implies (each brings the basis set, `hamiltonian` also `overlap` and `orbitals`), as the conventions list. A program refuses an output it cannot give with kind `unsupported`, code `not_applicable`. |
| `seed` | `list[Lineage]` | Lineages to start from, in order, when `lineage` has no history yet: the first with history is used, and with none the request starts fresh. Both IRC branches start from the transition state's lineage this way. A request seeded from a lineage runs after every earlier request of that lineage in the same list. The record names the lineage used. |
| `commit` | `bool` | Whether a success becomes `lineage`'s history. False stores nothing: a finite-difference fan-out in the center's lineage starts every displacement from the center, without keeping a state per displacement. In a list, a request reads its lineage's history as it stands at its own place: after every earlier committing request of that lineage, unaffected by later ones. In \[A, B (commit=False), C, D (commit=False)\], all in one lineage, B starts from A and D from C; B may run alongside C if it reads the history from before C. |

## qcdata.Accuracy

How tightly a calculation converges: targets, absolute and in atomic units.

Each field is the numerical error from convergence the caller can tolerate in that quantity; a field left out sets no target for it. It is a target, not a guarantee: the program picks the thresholds it expects to meet it (a DFT program: SCF orbital gradient and response residual; axtb: energy and charge change) and records the target, the thresholds and any error estimate it has under the shared record key `accuracy`. Explicit convergence settings are floors: a target may tighten them, never loosen them. Approximations (basis, grids, precision) are not covered.

A target is given two ways. The shared keyword `accuracy` (an object of these fields, read with `from_keywords`) is the input's own target: of `compute`, and of every session request that gives none. A request's `Request.accuracy` replaces it for that request. The keyword is part of the input, so of its calculation key: a tighter target is another calculation. A program with no convergence settings (a force field, an ML potential) accepts a target, keyword or request alike, and records it as met: empty `thresholds` and an `estimate` of 0.0 per target. A program whose convergence settings take no targets yet refuses it with kind `unsupported`.

Attributes:

| Name | Type | Description |
| --- | --- | --- |
| `energy` | `float \| None` | Target error of the energy (Eh). |
| `gradient` | `float \| None` | Target error of the largest absolute gradient component (Eh/bohr). |
| `hessian` | `float \| None` | Target error of the largest absolute Hessian element (Eh/bohr^2). |

### from\_keywords

```python
from_keywords(keywords: Mapping[str, Any]) -> Accuracy | None
```

Read the shared keyword `accuracy`: the input's own target, if it sets one.

The keyword is a JSON object of `Accuracy`'s targets (`{"energy": 1e-8, "gradient": 1e-6}`), never a bare number: an input's target applies to every calctype a session runs, so a number would have no single quantity to aim at. An `Accuracy` given in keywords is stored in this form (`ProgramSpec.keywords`).

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `keywords` | `Mapping[str, Any]` | The input's keywords (`ProgramSpec.keywords`). | *required* |

Returns:

| Type | Description |
| --- | --- |
| `Accuracy \| None` | The target, or None when the keywords set none (absent or null). |

Raises:

| Type | Description |
| --- | --- |
| `ProgramError` | Kind `input`: the value is not an object of positive, finite targets; code `unknown_key` for a key other than `energy`, `gradient` and `hessian`, and `no_effect` when it sets none. |

### of

```python
of(value: Accuracy | float | None, calctype: CalcType | str) -> Accuracy | None
```

Read a request's accuracy: a bare number targets its highest derivative.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `value` | `Accuracy \| float \| None` | An `Accuracy`, a number, or None. | *required* |
| `calctype` | `CalcType \| str` | The request's calculation type. | *required* |

Returns:

| Type | Description |
| --- | --- |
| `Accuracy \| None` | The accuracy, or None when the request gives none: the input's own target |
| `Accuracy \| None` | (`from_keywords`) then applies, else the session's settings. |

## qcdata.ProgramError

```python
ProgramError(error: ErrorInfo, results: Data | None = None, *, frame: Frame | None = None, output: ProgramOutput[Any, Any] | None = None)
```

A failed calculation: `ErrorInfo` raised, with what was computed before it failed.

Every program's `compute` and every session call raise it (or a subclass) when a calculation fails, an input the program refuses included; any other exception is a bug. A program catches this one class from its subprograms, whichever programs they are. A runner turns it into a failed `ProgramOutput` only where it needs data: a store, the outputs of a list, a worker's reply.

A program whose result is one output raises `ProgramError(out.error, output=out)` with its failed output, so that nothing it reached is lost (a trajectory's frames, its record and resolved settings); callers read `exc.output`. A failed session step raises with its `frame`.

Attributes:

| Name | Type | Description |
| --- | --- | --- |
| `error` |  | What went wrong, as a kind and code callers can branch on. |
| `frame` |  | The failed step, when there was one: its structure, partial results, warnings and record (an SCF's iteration history, its stability analyses). |
| `output` |  | The whole failed output, when the program has one. |
| `results` |  | What was computed before the failure, if anything: of the output's results type for a whole output, `SinglePointData` for a step. |

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `error` | `ErrorInfo` | What went wrong. | *required* |
| `results` | `Data \| None` | Partial results, if any; when not given, taken from `output`, else from `frame`. | `None` |
| `frame` | `Frame \| None` | The failed step, if any. | `None` |
| `output` | `ProgramOutput[Any, Any] \| None` | The failed output, if any. | `None` |

### of

```python
of(kind: ErrorKind | str, message: str, *, code: str | None = None, details: dict[str, Any] | None = None) -> ProgramError
```

Shorthand for a ProgramError without partial results.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `kind` | `ErrorKind \| str` | The error kind. | *required* |
| `message` | `str` | A human-readable explanation. | *required* |
| `code` | `str \| None` | A program-defined code refining the kind. | `None` |
| `details` | `dict[str, Any] \| None` | Structured facts about the failure (`ErrorInfo.details`). | `None` |

Returns:

| Type | Description |
| --- | --- |
| `ProgramError` | The exception. |

## qcdata.lineage\_key

```python
lineage_key(lineage: Any) -> str
```

The text a program keys a lineage's history by: its canonical JSON.

Keys sorted, compact separators, tuples as lists, so `("irc", "forward")` and `["irc", "forward"]` are the same lineage, in process and over a worker's wire.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `lineage` | `Any` | Any JSON value; None is the default lineage. | *required* |

Returns:

| Type | Description |
| --- | --- |
| `str` | The canonical JSON text. |

Raises:

| Type | Description |
| --- | --- |
| `TypeError` | The value is not JSON (a set, an object, ...). |
| `ValueError` | The value holds a non-finite number. |
