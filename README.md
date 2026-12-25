# nayelireidugvu-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m nayelireidugvu_kit.cli --help
```

```python
from nayelireidugvu_kit.core import NayelireidugvuTool

tool = NayelireidugvuTool()
print(tool)
```

## Layout

```
nayelireidugvu_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 nayelireidugvu
