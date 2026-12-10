A `File` object is rarely used directly by end users, but it is a common base class for `Input` and `Data` structures that may contain files. The `File` object enables transparent serialization of binary file data for serialization to `.json`, `.yaml`, or `.toml` which makes saving data structures to disk in a human-readable format or sending them over HTTP seamless even when they contain binary data.

## qcdata.Files

File model for handling string and binary data.

Binary data is encoded as base64 strings during serialization. `save` writes a text over 1 MiB (UTF-8) to its own file beside the saved file, as it does large arrays.

Attributes:

| Name | Type | Description |
| --- | --- | --- |
| `files` | `dict[str, str \| bytes]` | A dict mapping filename to str or bytes data. |

### add\_file

```python
add_file(filepath: Path | str, relative_dir: Path | None = None) -> None
```

Add a file to the object.

The file is added to the `files` attribute with the filename as the key and the file data as the value. UTF-8 decodable files are stored as `str`; all other files are stored as `bytes`.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `filepath` | `Path \| str` | The path to the file. | *required* |
| `relative_dir` | `Path \| None` | The directory to make the file relative to. Helpful when adding files from a subdirectory. | `None` |

> [!NOTE]
>
> **Example**
>
> ```python
>     my_obj.add_file("path/to/file.txt")
>     print(my_obj.files)
>     # Output: {"file.txt": "file data"}
> ```

### add\_files

```python
add_files(directory: StrOrPath, recursive: bool = False, exclude: list[str] | None = None) -> None
```

Add all files in a directory to the object.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `directory` | `StrOrPath` | The directory to add files from. | *required* |
| `recursive` | `bool` | Whether to recursively add files from subdirectories. | `False` |
| `exclude` | `list[str] \| None` | A list of filenames to exclude from the directory. | `None` |

### save\_files

```python
save_files(directory: StrOrPath = Path('.')) -> None
```

Write all files to the specified directory.

Text data is written in text mode and binary data in binary mode. Parent directories are created for filenames that contain relative paths.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `directory` | `StrOrPath` | The directory to write the files to. Created if it does not exist (its parent must already exist). Defaults to the current working directory. | `Path('.')` |
