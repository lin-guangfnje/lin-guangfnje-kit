# lin-guangfnje-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m lin_guangfnje_kit.cli --help
```

```python
from lin_guangfnje_kit.core import LinGuangfnjeTool

tool = LinGuangfnjeTool()
print(tool)
```

## Layout

```
lin_guangfnje_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 lin-guangfnje
