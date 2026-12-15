# Testing Rules

Non-mechanical anti-slop review rules for `pytest` (primary) and `unittest` suites covering test signal, independent oracles, mock discipline, isolation, fixtures, async tests, naming, and Ruff test boundaries. Surface pytest style (`PT`), broad raises (`B017`), `print` calls (`T20`), and commented-out code (`ERA001`) are handled by Ruff.

## Verify Real Behaviour

### Test Necessity and Signal

- **MUST NOT** write tautological or vacuous tests: assertions checking only `is not None`, `isinstance(...)`, or `len(...) >= 0`, smoke calls asserting only "did not raise", tests proving a mock returns what the test just configured, or tests verifying Python, standard-library, or third-party guarantees (such as `@dataclass` field storage or `Enum` member values) without project logic.
- **MUST NOT** weaken, guard with `if` or `try`, mark `@pytest.mark.xfail`, or rewrite existing assertions solely to make a failing test pass after a code change without verifying whether the specification or the implementation is wrong.
- **SHOULD** test observable contracts, state transitions, invariants, and failure modes instead of chasing line-coverage metrics; prefer one focused test per equivalence class over cloned happy-path tests.
- **SHOULD** add a failing regression test reproducing a defect before fixing it when practical.

  ```python
  from dataclasses import dataclass

  import pytest


  @dataclass(frozen=True, slots=True)
  class RetryPolicy:
      max_attempts: int = 3

      def __post_init__(self) -> None:
          if self.max_attempts < 1:
              msg = "max_attempts must be at least 1"
              raise ValueError(msg)


  # Good: verifies domain invariant validation rather than field assignment
  def test_retry_policy_rejects_non_positive_attempts() -> None:
      with pytest.raises(ValueError, match="max_attempts must be at least 1"):
          RetryPolicy(max_attempts=0)


  # Bad: tests dataclass storage mechanics and asserts a vacuous truth
  def test_retry_policy_stores_attempts() -> None:
      policy = RetryPolicy(max_attempts=2)
      assert policy is not None
      assert policy.max_attempts == 2
  ```

### Independent Oracles and Strong Assertions

- **MUST NOT** compute `expected` by duplicating the production formula, regex, branching logic, or helper under test; derive expected values from independent domain examples, hand-calculated cases, round-trip or algebraic invariants, or reference outputs.
- **MUST NOT** place assertions solely inside conditional branches (`if result:`) or unverified loops (`for item in items:`) where an empty or falsy result passes silently without executing any check.
- **SHOULD** assert exact domain outcomes or structured contracts rather than loose substrings (`"error" in body`) or brittle full-string snapshots coupled to timestamps, generated IDs, or irrelevant formatting.
- **SHOULD** use native `assert` in `pytest` (or `TestCase` assertions in `unittest` suites), assert specific exceptions with `pytest.raises(..., match=...)` or `TestCase.assertRaisesRegex` when the message distinguishes failure reasons, and wrap only the single raising call (`PT012`, `B017`).

  ```python
  # Good: independent hand-verified expectations and explicit sequence check
  def test_apply_discount_rounds_cents_down_for_vip() -> None:
      assert apply_discount(1999, tier="vip") == 1699


  def test_parse_items_preserves_order() -> None:
      items = parse_items("A1,B2")
      assert [item.sku for item in items] == ["A1", "B2"]


  # Bad: mirrors production logic and silently passes when items is empty
  def test_apply_discount_mirrors_formula() -> None:
      rate = 0.15 if is_vip("vip") else 0.0
      assert apply_discount(1999, tier="vip") == int(1999 * (1 - rate))


  def test_parse_items_vacuous_loop() -> None:
      for item in parse_items("A1,B2"):
          assert item.sku
  ```

### Mock and Fake Discipline

- **MUST** restrict mocks and patches to true external or non-deterministic boundaries (outbound HTTP/RPC clients, clocks, randomness, OS/process calls); **MUST NOT** mock the unit under test, pure domain functions, value objects, in-memory collections, or fast deterministic internal collaborators.
- **MUST** constrain `unittest.mock` objects to the real interface using `autospec=True` or `spec_set=` (or type-checked `Protocol` fakes) so renamed methods, wrong signatures, and assertion typos fail loudly instead of passing on arbitrary attributes.
- **SHOULD** prefer small in-memory fakes, stubs, or `tmp_path` over `MagicMock` chains, verifying returned values and state transitions rather than internal call choreography (`mock_calls`); assert call arguments only when the outbound interaction itself is the contract (such as webhook delivery or retry counts).
- **SHOULD NOT** patch or inspect private helpers and internal attributes (`_helper`, `_cache`) of a unit when testing its public behaviour. Importing an internal module or helper directly as the unit under test is allowed ([Style Rules](style-rules.md#public-api-and-exports)); patching private internals while testing a public facade creates brittle coupling.

  ```python
  from unittest.mock import create_autospec


  # Good: autospec constrains the external gateway; asserts result and contract
  def test_charge_order_returns_receipt_from_gateway() -> None:
      gateway = create_autospec(PaymentGateway, instance=True, spec_set=True)
      gateway.charge.return_value = Receipt(id="rcpt_1", paid_cents=500)

      receipt = charge_order(Order(id="ord_1", cents=500), gateway=gateway)

      assert receipt == Receipt(id="rcpt_1", paid_cents=500)
      gateway.charge.assert_called_once_with(order_id="ord_1", amount_cents=500)
  ```

  ```python
  from unittest.mock import MagicMock

  import pytest


  # Bad: unspec'd MagicMock patches an internal helper and hides real payload logic
  def test_charge_order_patches_internal_helper(
      monkeypatch: pytest.MonkeyPatch,
  ) -> None:
      fake_build = MagicMock(return_value={"amount": 500})
      monkeypatch.setattr("myapp.billing._build_gateway_payload", fake_build)
      gateway = MagicMock()

      charge_order(Order(id="ord_1", cents=500), gateway=gateway)

      fake_build.assert_called_once()
  ```

## Isolate and Stabilize

### Isolation and Determinism

- **MUST** keep unit tests isolated from network access, real wall clocks, unseeded randomness, ambient `os.environ` or working directory mutations, and execution order by injecting dependencies, freezing clocks, seeding `random.Random(...)`, or scoping overrides with `monkeypatch`.
- **MUST** use `tmp_path` or `tempfile.TemporaryDirectory` for real filesystem tests (`S108` is ignored in `tests/**` only for inert dummy path strings, not writing files to `/tmp`).
- **MUST** clean up spawned tasks, threads, sockets, and global registrations via `yield` fixtures, context managers, or `TestCase.addCleanup`.
- **SHOULD NOT** synchronize concurrent work with `time.sleep()` or `asyncio.sleep()` guesswork; synchronize via `asyncio.Event`, `threading.Event`, injected clocks, or bounded waits.

  ```python
  from pathlib import Path

  import pytest


  # Good: isolated temp workspace and scoped environment override
  def test_save_report_writes_to_configured_dir(
      tmp_path: Path,
      monkeypatch: pytest.MonkeyPatch,
  ) -> None:
      monkeypatch.setenv("APP_REPORT_DIR", str(tmp_path))

      out_path = save_report("summary")

      assert out_path == tmp_path / "summary.txt"
      assert out_path.read_text(encoding="utf-8") == "summary\n"
  ```

  ```python
  import os


  # Bad: writes into /tmp and leaks environment mutation across tests
  def test_save_report_leaks_global_state() -> None:
      os.environ["APP_REPORT_DIR"] = "/tmp/reports"
      out_path = save_report("summary")
      assert out_path.exists()
  ```

### Fixtures, Factories, and Parameterization

- **SHOULD** favour locally readable Arrange steps (DAMP over over-DRY): avoid hiding assertion-critical inputs inside multi-hop `conftest.py` fixture chains or "god factories" whose implicit defaults tests rely on silently; pass explicit overrides at the call site for every field tied to the assertion.
- **SHOULD** restrict `autouse=True` fixtures to cross-cutting safety guards (blocking outbound sockets, resetting shared global registries, isolating environment variables) and **SHOULD NOT** use them to silently preload domain records; **SHOULD** use `@pytest.mark.usefixtures(...)` for side-effect-only fixtures instead of unused parameters (`ARG` is ignored in `tests/**`, so watch for dead parameters in test helpers and fakes too).
- **SHOULD** parameterize equivalence classes of one behaviour with `@pytest.mark.parametrize` (or `TestCase.subTest`), supplying explicit `id=` labels when inputs are non-obvious, and avoid mixing unrelated success/failure paths via `if` branches inside a single parametrized test.
- **SHOULD** keep test helpers plain and branch-free so test code never needs tests of its own.

  ```python
  import pytest


  # Good: separate, branch-free parametrized tests per contract
  @pytest.mark.parametrize(
      ("raw_limit", "expected"),
      [
          pytest.param("1", 1, id="minimum-valid"),
          pytest.param("100", 100, id="maximum-valid"),
      ],
  )
  def test_parse_limit_accepts_bounds(raw_limit: str, expected: int) -> None:
      assert parse_limit(raw_limit) == expected


  @pytest.mark.parametrize("raw_limit", ["0", "-5", "abc", ""])
  def test_parse_limit_rejects_invalid_values(raw_limit: str) -> None:
      with pytest.raises(ValueError, match="limit must be between 1 and 100"):
          parse_limit(raw_limit)


  # Bad: conditional branching merges unrelated contracts in one test
  @pytest.mark.parametrize(
      ("raw_limit", "expected", "should_fail"),
      [("1", 1, False), ("0", None, True)],
  )
  def test_parse_limit_mixed(
      raw_limit: str,
      expected: int | None,
      *,
      should_fail: bool,
  ) -> None:
      if should_fail:
          with pytest.raises(ValueError):
              parse_limit(raw_limit)
      else:
          assert parse_limit(raw_limit) == expected
  ```

### Async Testing

- **MUST** use `AsyncMock` (with `spec_set=` or `autospec=True`) or `async def` fakes for coroutine collaborators; **MUST NOT** substitute a synchronous `MagicMock` for an async callable or ignore unawaited-coroutine warnings.
- **SHOULD** verify `asyncio.CancelledError` propagation, `asyncio.timeout` bounds, and `async with` or `TaskGroup` cleanup on async failure paths without relying on real wall-clock sleeps.

  ```python
  import asyncio
  from unittest.mock import create_autospec

  import pytest


  # Good: create_autospec builds an AsyncMock for async methods; no sleep needed
  async def test_fetch_profile_propagates_cancellation() -> None:
      client = create_autospec(AsyncProfileClient, instance=True, spec_set=True)
      client.get.side_effect = asyncio.CancelledError

      with pytest.raises(asyncio.CancelledError):
          await fetch_profile("u_1", client=client)

      client.get.assert_awaited_once_with("u_1")
  ```

## Structure and Document Tests

### Naming, Layout, and Annotations

- **SHOULD** name tests `test_<behaviour>_<condition>_<expected>` so failures explain what broke from the test ID alone, structure each test as Arrange–Act–Assert verifying one behaviour, and omit `# Arrange` / `# Act` / `# Assert` narration comments or docstrings that merely restate the test name.
- **MAY** omit parameter and return type annotations on individual test functions and simple fixture parameters (`ANN` is ignored in `tests/**`), while **SHOULD** annotate shared test helpers, fake classes, and typed fixtures so static checkers catch contract drift.
- **SHOULD** pair happy-path checks with boundary and failure-mode tests: `None` and empty inputs, zero/negative and off-by-one limits, malformed boundary payloads, and path-traversal guards (`is_relative_to()`).

**Integrated example.**

```python
from pathlib import Path
from typing import Protocol

import pytest


class Clock(Protocol):
    """Provides deterministic UTC timestamps in tests."""

    def now_iso(self) -> str: ...


class _FixedClock:
    def __init__(self, timestamp: str) -> None:
        self._timestamp = timestamp

    def now_iso(self) -> str:
        return self._timestamp


def test_archive_note_rejects_path_traversal(tmp_path: Path) -> None:
    clock = _FixedClock("2026-11-20T00:00:00Z")

    with pytest.raises(ValueError, match="escapes the base directory"):
        archive_note(base_dir=tmp_path, relative_name="../secret.txt", clock=clock)

    assert list(tmp_path.iterdir()) == []
```

### Ruff Test Boundary

- **MUST NOT** expand `tests/**` or `conftest.py` Ruff ignores (`S101`, `S105`–`S108`, `S311`, `ANN`, `ARG`, `D`, `FBT001`, `FBT002`, `TC`) to production code; **MUST** restrict `S105`–`S107` and `S311` to obvious dummy credentials and deterministic test data.
- **MUST** apply the same inline suppression discipline in tests as in production code ([Language Rules](language-rules.md#suppressions)): coded suppression with a specific reason (`# noqa: <CODE>  # <reason>` or `# NOCHECK: <reason>`).
