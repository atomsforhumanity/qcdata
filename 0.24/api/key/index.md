# Calculation key

`calculation_key` says when two inputs are the same calculation: a store files each result under it, and a lookup by key returns a stored result only for the same calculation written the same way. It is computed from the input alone; which code produced a stored result is recorded with each run, not hashed into the key. The rules, and what is left out, are in [Conventions](<https://qcdata.docs.afh.org/0.24/conventions/index.md#calculation-key>).

```python
from qcdata import calculation_key

key = calculation_key(prog_input)  # "k1:f996..."
```

## qcdata.calculation\_key

```python
calculation_key(inp: FileInput | ProgramInput) -> str
```

Return the key under which a store files the calculation `inp` requests.

The key is `"k1:"` and the sha256 hex digest of the canonical JSON form of the input as given. It names the calculation only: which code produced a stored result (each program's numerics identity) is recorded with each run by the runner and the store, not hashed into the key. The canonical form has:

- keys sorted;
- numbers normalized: an integral float is written as an integer (`100.0` as `100`, `-0.0` as `0`), any other float in its shortest round-trip form;
- fields at their default left out, so adding a field to qcdata never changes an old key;
- coordinates in bohr rounded to 1e-10 and written as integers, atom order kept;
- every other array field (a `given` Hessian, orbital coefficients) as `{"array": shape, "dtype": dtype, "sha256": digest}`, the digest of its C-order little-endian bytes: float64 with `-0.0` as `0.0`, integers in their own dtype. Arrays inside free-form values such as `keywords` stay JSON numbers;
- attached files by the sha256 of their bytes (UTF-8 for text);
- subprograms canonicalized the same way, in order.

Left out: `extras` at every level, structure identifiers, and the resource keywords `threads`, `memory_gib` and `device_memory_gib` at the top level of `keywords`, in the input and in every subprogram. Everything else counts, `given` and `backend` included. Spellings are not normalized: a synonym or a default written out explicitly gives another key.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `inp` | `FileInput \| ProgramInput` | The input as given. A bare `ProgramSpec` is not a calculation; bind it to a structure with `ProgramInput.from_spec` first. | *required* |

Returns:

| Type | Description |
| --- | --- |
| `str` | The key, `"k1:"` followed by 64 hex digits. |

Raises:

| Type | Description |
| --- | --- |
| `TypeError` | `inp` is not an input, or it holds a value JSON cannot represent (a set, bytes outside `files`, a mapping with non-string keys). |
| `ValueError` | The input holds a non-finite number. |
