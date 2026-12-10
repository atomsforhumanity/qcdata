`json_dumps()` uses JSON serialization for both individual models and lists, including paths, binary files, scientific arrays, and automatic qcdata version stamps. It defaults to `exclude_unset=True` for compact output; pass `False` to include unset/default-valued fields. It accepts `indent` for formatting. Additional model-dump options apply consistently to both forms; `mode`, if supplied, must be `"json"`.

## qcdata.json\_dumps

```python
json_dumps(obj: BaseModel | list[BaseModel], exclude_unset: bool = True, indent: int | None = None, **model_dump_kwargs: Any) -> str
```

Serialization helper for lists of pydantic objects.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `obj` | `BaseModel \| list[BaseModel]` | The object to serialize. Either a single pydantic object or a list of pydantic objects. | *required* |
| `exclude_unset` | `bool` | Whether to exclude fields omitted during construction. Defaults to True for compact output; pass False to include all fields. | `True` |
| `indent` | `int \| None` | JSON indentation, or None for compact output. | `None` |
| `**model_dump_kwargs` | `Any` | Additional keyword arguments to pass to model\_dump. Serialization always uses JSON mode. | `{}` |

## qcdata.to\_multi\_xyz

```python
to_multi_xyz(structures: Iterable[Structure]) -> str
```

Create a multi-structure XYZ string from a list of structures.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `structures` | `Iterable[Structure]` | An Iterable of Structure objects. | *required* |

Returns:

| Type | Description |
| --- | --- |
| `str` | The multi-structure XYZ string. |
