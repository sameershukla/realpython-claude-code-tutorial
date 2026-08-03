# Use Claude Code to Add Tests to an Existing Python Function

When you inherit a Python module with no tests, or when a code reviewer flags a branch your suite forgot, Claude Code can help you quickly build an initial test suite. It is Anthropic’s command-line coding assistant, and it reads your repository the way a new teammate would: file by file, following the type hints and the control flow. This tutorial shows you how to point it at one untested function and get pytest coverage worth committing.

## The function

Think about a utility function to parse an HTTP `Retry-After` header into a number of seconds that you could use in `time.sleep`. The header value could be given to you as an integer, HTTP-date, or even a malformed value by some upstream proxy. Each format has its own branch. The past-date case for HTTP-date needs a floor at zero, otherwise your client sleeps for a negative duration and your retry logic silently breaks.

```python
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime


def parse_retry_after(header_value: str) -> int:
    """Returns number of seconds to wait according to Retry-After HTTP header."""
    header_value = header_value.strip()

    if header_value.isdigit():
        return int(header_value)

    try:
        retry_at = parsedate_to_datetime(header_value)
    except (TypeError, ValueError) as exc:
        message = f"Invalid Retry-After: {header_value!r}"
        raise ValueError(message) from exc

    now = datetime.now(timezone.utc)
    delta = (retry_at - now).total_seconds()

    return max(0, int(delta))
```

## Ask Claude Code to write the tests
From the project root, provide a plain English instruction to Claude Code: 

```bash
claude "Write pytest cases for parse_retry_after in utils.py. Cover happy paths, edge cases, and invalid input."
```
Here, Claude Code loads the file, looks at the type hint, explores all three branches, and creates a test module. The branch for integers uses `pytest.mark.parametrize`, the branch for HTTP date uses a live `datetime` object while the branch for malformed input uses `pytest.raises`. You review the file, execute `pytest`, and commit your code. No need to switch contexts to Stack Overflow, no need to half remember the structure of the `parametrize` decorator, and no need to write four assert statements.

```python
from datetime import datetime, timedelta, timezone

import pytest

from utils import parse_retry_after


@pytest.mark.parametrize(
    ("header", "expected"),
    [
        ("120", 120),
        ("0", 0),
        ("  30  ", 30),
    ],
)
def test_integer_seconds(header: str, expected: int) -> None:
    assert parse_retry_after(header) == expected


def test_http_date_in_future() -> None:
    future = datetime.now(timezone.utc) + timedelta(seconds=60)
    header = future.strftime("%a, %d %b %Y %H:%M:%S GMT")

    wait_seconds = parse_retry_after(header)

    assert 58 <= wait_seconds <= 60


def test_http_date_in_past_returns_zero() -> None:
    past = datetime.now(timezone.utc) - timedelta(hours=1)
    header = past.strftime("%a, %d %b %Y %H:%M:%S GMT")

    assert parse_retry_after(header) == 0


@pytest.mark.parametrize(
    "bad_header",
    [
        "nonsense",
        "",
        "yesterday",
    ],
)
def test_invalid_header_raises(bad_header: str) -> None:
    with pytest.raises(ValueError):
        parse_retry_after(bad_header)
```

## Why these are the right tests
The generated suite is worth reading closely, because the choices reveal what Claude Code inferred from the source. The integer-seconds tests include zero and a whitespace-padded value, which locks in the function's own trimming behavior so a future refactor cannot silently drop it. The HTTP-date test builds its expected value from `datetime.now`, rather than hard-coding a fixed string, so the test does not rot when someone runs it in six months. The past-date case explicitly asserts a return of zero, which pins the `max(0, ...)` floor as intentional behavior rather than an accident of the implementation. The invalid-input cases use `parametrize` with three distinct failure modes, so a regression that starts accepting empty strings cannot hide behind a single passing assertion. When writing tests under time pressure, most engineers cover only the happy path and move on.

## When to skip it
Two situations warrant caution. Claude Code writes tests against the code as it exists. If `parse_retry_after` has a latent bug, the generated tests pin that bug as the expected behavior, and your suite passes while your users retry too aggressively. Read the tests before you trust them. Also, be careful when correctness depends on domain invariants Claude Code cannot see from the code, like an SLA prohibiting waits above 300 seconds. Those tests still fall to you to write.

Try the prompt out on one function in a familiar project.
