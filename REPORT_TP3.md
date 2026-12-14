# TP 3 — Student Team Report: TDD Relay & CampusPay

**Course:** Engineering Tools — Session 3 (CM3)  
**Institution:** EPITA — School of Engineering and Computer Science  
**Instructor:** Ismail Lachheb  

---

## 👥 Team Information

| Role | Student Full Name | EPITA Login | GitHub Username | Assigned Lead Responsibility |
| :--- | :--- | :--- | :--- | :--- |
| **Student A** | Araib Farooq | `araib.farooq` | `@araib-farooq` | Cycle 1 Tests (RED) & Cycle 3 Logic (GREEN) |
| **Student B** | Aaryan Anand Dhorey | `aaryan-anand.dhorey` | `@dhoreyaaryananand-art` | Cycle 2 Tests (RED) & Cycle 1 Logic (GREEN) |
| **Student C** | Adithya Panjiyara | `adithya.panjiyara` | `@Adithya-Panjiyara` | Cycle 3 Tests (RED) & Cycle 2 Logic (GREEN) |

- **Team / Group ID:** `10`
- **Team GitHub Repository:** `https://github.com/araib-farooq/Engineering-Tools---TP3`

---

## Part 1: Scaffolding, PyTest Setup & Fixture Architecture

### 1. PyTest Fixture Lifecycle (`yield` vs `return`)
*Explain why your `empty_repo` fixture in `conftest.py` uses `yield` instead of a plain `return`. Describe what happens before the `yield`, during test execution, and after the `yield`:*

> **Answer:**
> Before yield, empty_repo creates a fresh WalletRepository. The test receives that instance at yield and uses it for its operations. After the test, pytest resumes the fixture and calls repo.clear() for teardown, even if the test fails after setup. A plain return would not provide this post-test cleanup.

### 2. State Isolation & Flaky Tests
*Why is state isolation between tests critical? What would happen if `empty_repo` were scoped as `scope="session"` and tests mutated the same dictionary without cleanup?*

> **Answer:**
> Function-scoped fixtures prevent tests from sharing mutable repository state. With session scope and no cleanup, wallets and balances could persist between tests, causing duplicate-account errors or unexpected balances depending on execution order. Fresh repositories make tests independent and reproducible.

---

## Part 2: TDD Cycle 1 — Models, Validation & Parametrization

**Tests Lead (RED):** Student A  
**Logic Implementer (GREEN):** Student B  

### 1. Inventory of Tests Designed for Cycle 1

| Test Function Name | Targeted Function / Class | Assertion Type / Expected Behavior |
| :--- | :--- | :--- |
| `test_wallet_creation_valid` | `Wallet` | Valid attributes initialization |
| `test_wallet_creation_negative_balance_raises` | `Wallet` | `NegativeBalanceError` on negative balance |
| `test_calculate_discount_valid` | `calculate_discount` | Parametrized discount calculations |
| `test_calculate_discount_invalid_profile_raises` | `calculate_discount` | `InvalidProfileError` on unrecognized profile |
| `test_wallet_creation_invalid_profile_raises` | `Wallet` | `InvalidProfileError` for unknown profile |
| `test_calculate_discount_negative_amount_raises` | `calculate_discount` | `ValueError` for negative amount |

The five initially incomplete wallet tests were completed in the later edge-case commit `1ed354f` (`test: cover wallet validation edge cases`). The final wallet suite contains 10 passing cases.

### 2. Parametrized Discount Matrix
*Paste the code snippet of your `@pytest.mark.parametrize` test:*

```python
@pytest.mark.parametrize(
    "amount_cents, profile, expected_discount",
    [
        (1000, "boursier", 200),
        (1555, "boursier", 311),
        (1000, "standard", 0),
        (0, "boursier", 0),
        (0, "standard", 0),
    ],
)
def test_calculate_discount_valid(amount_cents, profile, expected_discount):
    result = calculate_discount(amount_cents, profile)
    assert result == expected_discount
```

### 3. Git TDD Evidence
- **Commit SHA for Failing Tests (RED):** `72deed9` — *Commit message: `test(cycle1): add wallet validation and discount tests`*
- **Commit SHA for Passing Logic (GREEN):** `8c255d8` — *Commit message: `feat(cycle1): implement wallet validation and discount logic`*

---

## Part 3: TDD Cycle 2 — In-Memory Store & Atomic Transfers

**Tests Lead (RED):** Student B  
**Logic Implementer (GREEN):** Student C  

### 1. Inventory of Tests Designed for Cycle 2

| Test Function Name | Targeted Requirement | Expected Behavior |
| :--- | :--- | :--- |
| `test_add_and_get_wallet` | Storage & Retrieval | Store and retrieve wallet by ID |
| `test_add_duplicate_wallet_raises` | Deduplication | `DuplicateAccountError` on existing ID |
| `test_transfer_success` | Transfer logic | Funds moved accurately between accounts |
| `test_transfer_insufficient_funds_leaves_balances_untouched` | Atomicity guarantee | State unchanged on transfer failure |
| `test_get_nonexistent_wallet_raises` | Missing account | `AccountNotFoundError` |
| `test_transfer_negative_amount_raises` | Amount validation | `ValueError` |
| `test_transfer_to_self_raises` | Self-transfer validation | `ValueError` |
| `test_transfer_unknown_account_raises` | Missing source account | `AccountNotFoundError` |

### 2. Atomic Transfer Verification
*Paste the code of your test proving that no funds were deducted when a transfer failed:*

```python
def test_transfer_insufficient_funds_leaves_balances_untouched(funded_repo):
    with pytest.raises(InsufficientFundsError):
        funded_repo.transfer("bob.epita", "alice.epita", 9999)

    assert funded_repo.get_wallet("bob.epita").balance_cents == 2000
    assert funded_repo.get_wallet("alice.epita").balance_cents == 5000
```

### 3. Git TDD Evidence
- **Commit SHA for Failing Tests (RED):** `38a314e` — *Commit message: `test(cycle2): complete repository and atomic transfer tests`*
- **Commit SHA for Passing Logic (GREEN):** `ff97937` — *Commit message: `feat(cycle2): implement WalletRepository in-memory store and transfer`*

---

Additional fixture commit: `99cb71b`. RED run: 3 failures and 5 setup errors caused by unimplemented repository methods.

---

## Part 4: TDD Cycle 3 — External Isolation & Mocking with `monkeypatch`

**Tests Lead (RED):** Student C  
**Logic Implementer (GREEN):** Student A  

### 1. Inventory of Tests Designed for Cycle 3

| Test Function Name | Mock Target | Simulating Scenario |
| :--- | :--- | :--- |
| `test_notification_missing_api_key_raises` | `monkeypatch.delenv` | Missing `CAMPUSPAY_API_KEY` |
| `test_notification_success_mocked` | `monkeypatch.setattr` | Fake HTTP 200 without network |
| `test_notification_network_failure_handled` | `monkeypatch.setattr` | `requests.exceptions.ConnectionError` |
| `test_pay_with_discount_success` | Mocked post + funded repo | End-to-end payment with discount |
| `test_notification_http_500_raises` | `monkeypatch.setattr` | HTTP 500 raises `NotificationFailedError` |
| `test_pay_with_discount_insufficient_funds_raises` | Mocked post + funded repo | No deduction or notification on insufficient funds |

### 2. Network Isolation Proof
*Explain how your test proves that no real network packets were transmitted during test runs:*

> **Answer:**
> In `test_notification_success_mocked`, `monkeypatch.setenv` supplies a dummy API key and `monkeypatch.setattr(requests, "post", fake_post)` replaces the HTTP call with a local function returning `DummyResponse(status_code=200)`. The fake checks the authorization header, student ID, amount, message and timeout. The assertion `calls == [service.notification_url]` verifies exactly one invocation of the fake. Other tests simulate a connection failure and HTTP 500 without sending requests. The payment test verifies an 800-cent charge, a 4200-cent remaining balance and one mocked notification; the insufficient-funds test verifies an unchanged balance and no notification. Pytest restores patched attributes and environment variables after each test. These checks demonstrate isolation of the tested HTTP call path, rather than a packet capture of the entire process.

### 3. Git TDD Evidence
- **Commit SHA for Failing Tests (RED):** `131e34f` — *Commit message: `test(cycle3): add mocked notification and payment integration tests`*
- **Commit SHA for Passing Logic (GREEN):** `36e24d1` — *Commit message: `feat(cycle3): implement resilient PaymentService`*

---

## Part 5: Quality Gate & Coverage Report

Paste the terminal output of:
```bash
uv run pytest --cov=src --cov-branch --cov-report=term-missing
```

```text
Name                         Stmts   Miss Branch BrPart  Cover   Missing
------------------------------------------------------------------------
src/campuspay/__init__.py         5      0      0      0   100%
src/campuspay/exceptions.py      16      0      0      0   100%
src/campuspay/repository.py      29      0     10      0   100%
src/campuspay/service.py         30      0      6      0   100%
src/campuspay/wallet.py          21      0     10      0   100%
------------------------------------------------------------------------
TOTAL                          101      0     26      0   100%
Required test coverage of 85.0% reached. Total coverage: 100.00%
```

- **Final Branch Coverage Percentage:** `100%`

The coverage table above is transcribed from the terminal screenshot. A separate `uv run pytest -q` run reported `24 passed in 0.01s` (10 wallet, 8 repository and 6 service cases). All 101 statements and 26 branches were covered. Both the minimum 85% requirement and the 90% target were exceeded.
