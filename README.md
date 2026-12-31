# he-zhifpw-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m he_zhifpw_kit.cli --help
```

```python
from he_zhifpw_kit.core import HeZhifpwTool

tool = HeZhifpwTool()
print(tool)
```

## Layout

```
he_zhifpw_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 he-zhifpw
