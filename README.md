# jared-guzmangn-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m jared_guzmangn_kit.cli --help
```

```python
from jared_guzmangn_kit.core import JaredGuzmangnTool

tool = JaredGuzmangnTool()
print(tool)
```

## Layout

```
jared_guzmangn_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 jared-guzmangn
