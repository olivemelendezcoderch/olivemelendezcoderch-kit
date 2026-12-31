# olivemelendezcoderch-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m olivemelendezcoderch_kit.cli --help
```

```python
from olivemelendezcoderch_kit.core import OlivemelendezcoderchTool

tool = OlivemelendezcoderchTool()
print(tool)
```

## Layout

```
olivemelendezcoderch_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 olivemelendezcoderch
