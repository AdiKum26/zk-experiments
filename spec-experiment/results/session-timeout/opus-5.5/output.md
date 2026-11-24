Read 
Completed with input: {
  "path": "/Users/adityakumar/Research/sdo/zk-experiments/spec-experiment/SessionTest.java"
}

Read 
Completed with input: {
  "path": "/Users/adityakumar/Research/sdo/zk-experiments/spec-experiment/SessionTest.java",
  "forceReadLargeFiles": true
}

# Candidate specifications: session timeout negotiation

**Sources:** only `testSessionTimeoutAccess` and `testMinMaxSessionTimeout` in `SessionTest.java`, plus that file's setup, constants and helpers. The commented-out `testSessionReuse` is not used as evidence.

## Shared context

- **Setup (`setUp`):** each test gets a fresh standalone server: `new ZooKeeperServer(tmpDir, tmpDir, TICK_TIME)`. `waitForServerUp` must succeed before the test body runs.
- **Constants:**
  - `TICK_TIME = 3000` ms is a fixture choice. It is configurable, not universal.
  - `MINSESS = 20000` and `MAXSESS = 240000` are test-local override values. They are configurable.
  - The multipliers `2` and `20` appear only inside the expected values (`TICK_TIME * 2`, `TICK_TIME * 20`). Whether they are fixed implementation constants is inferred, not shown.
- **Helper `createClient(timeout)`:** it connects with the requested `timeout`. If `SyncConnected` doesn't arrive within `timeout` ms, it calls `fail("Unable to connect to server")`. So each assertion also implicitly requires a successful connection within the requested timeout.
- **Observable output:** the client-side `zk.getSessionTimeout()`. The tests never observe the server's internal value, and never check it after `close()`.

### Test cases (requested → asserted)

| Test | Bounds in effect | Requested | Expected | Assertion |
|---|---|---|---|---|
| testSessionTimeoutAccess | defaults | 12000 | 12000 | `assertEquals(TICK_TIME * 4, zk.getSessionTimeout())` |
| testSessionTimeoutAccess | defaults | 3000 | 6000 | `assertEquals(TICK_TIME * 2, zk.getSessionTimeout())` |
| testSessionTimeoutAccess | defaults | 90000 | 60000 | `assertEquals(TICK_TIME * 20, zk.getSessionTimeout())` |
| testMinMaxSessionTimeout | min=20000, max=240000 | 120000 | 120000 | `assertEquals(timeout, zk.getSessionTimeout())` |
| testMinMaxSessionTimeout | min=20000, max=240000 | 10000 | 20000 | `assertEquals(MINSESS, zk.getSessionTimeout())` |
| testMinMaxSessionTimeout | min=20000, max=240000 | 480000 | 240000 | `assertEquals(MAXSESS, zk.getSessionTimeout())` |

---

## P1 — The negotiated timeout is the requested timeout clamped to [min, max]

1. **ID:** P1-CLAMP
2. **Statement:** After a client connects, `getSessionTimeout()` returns the negotiated timeout, not necessarily the requested one:
   - between the bounds → exactly the requested value;
   - below the minimum → exactly the minimum;
   - above the maximum → exactly the maximum.
3. **Preconditions:**
   - Standalone server; a single client connects successfully.
   - The client is created without a session ID or password.
   - The minimum is no greater than the maximum (true in both configurations).
4. **Inputs and outputs:**
   - Inputs: the requested timeout (a constructor argument) and the server's effective min and max.
   - Output: `zk.getSessionTimeout()` while connected.
5. **Evidence:** all six assertions in the table.
6. **What the tests establish:** the in-range, below-min and above-max cases each hold at one point under each of two bound configurations. Out-of-range requests are set to the bound exactly, not rounded or rejected.
7. **Inferred generalization:** for every requested value R, negotiated = max(min, min(R, max)). The tests do not prove this.
8. **Uncertainty:**
   - Untested values: R exactly equal to min or max, zero or negative R, and min > max.
   - Untested setups: multiple servers or quorum.
   - Whether the client or the server performs the clamping is not visible.
   - The value of `getSessionTimeout()` after `close()` or before connecting is not checked.
   - Whether reconnecting with an existing session ID re-negotiates is not covered.
9. **Satisfying example:** bounds [6000, 60000], request 90000 → `getSessionTimeout()` returns 60000.
10. **Violating example:** bounds [6000, 60000], request 3000 → returns 3000 (not raised), or returns 5000, or the connection is refused.

## P2 — Default bounds derive from tickTime (min = 2×tickTime, max = 20×tickTime)

1. **ID:** P2-DEFAULT-BOUNDS
2. **Statement:** If min and max are not configured, the effective minimum is 2 × tickTime and the effective maximum is 20 × tickTime.
3. **Preconditions:** the server is built with tickTime = 3000; `setMinSessionTimeout` and `setMaxSessionTimeout` are never called.
4. **Inputs and outputs:**
   - Inputs: tickTime and the requested timeout.
   - Output: `getSessionTimeout()`.
5. **Evidence:** in `testSessionTimeoutAccess`, `assertEquals(TICK_TIME * 2, …)` for a request of `TICK_TIME`, and `assertEquals(TICK_TIME * 20, …)` for a request of `TICK_TIME * 30`.
6. **What the tests establish:** with tickTime = 3000, a request of 3000 yields 6000 and a request of 90000 yields 60000. A request of 12000 passes through unchanged, which is consistent with 12000 lying within the default range.
7. **Inferred generalization:** the default bounds scale linearly with tickTime, with fixed factors 2 and 20.
8. **Uncertainty:**
   - Only one tickTime value is tested. A fixed default min of 6000 and max of 60000 would pass the same assertions.
   - The tests show only that the effective min is at least 6000 and the effective max is at most 60000. They don't show these are the exact bounds: a min anywhere in (3000, 6000] or a max anywhere in [60000, 90000) are ruled out only if P1's exact-clamp reading is assumed.
   - The value meaning "unset" (for example −1) is not shown.
9. **Satisfying example:** tickTime 3000, request 1000 → 6000.
10. **Violating example:** tickTime 3000, request 90000 → 90000 (no default max applied).

## P3 — Configured min and max override the defaults, including at runtime

1. **ID:** P3-CONFIGURED-BOUNDS
2. **Statement:** Values set via `setMinSessionTimeout` and `setMaxSessionTimeout` replace the tickTime-derived defaults for sessions created afterwards, even if the server is already running.
3. **Preconditions:**
   - Calls are made on `serverFactory.getZooKeeperServer()` after `startup` and before any client connects.
   - MINSESS = 20000 ≥ the default min of 6000; MAXSESS = 240000 ≥ the default max of 60000.
4. **Inputs and outputs:**
   - Inputs: the configured min and max, and the requested timeout.
   - Output: `getSessionTimeout()`.
5. **Evidence:** the three `testMinMaxSessionTimeout` assertions.
6. **What the tests establish:**
   - The request of 120000 is honored even though it exceeds the default max of 60000, so the configured max replaced the default.
   - The request of 10000 is raised to 20000 even though it exceeds the default min of 6000, so the configured min replaced the default.
   - Above the new max, 480000 is lowered to 240000.
7. **Inferred generalization:**
   - Effective bound = the configured value if set, otherwise the default.
   - Changes apply to new sessions without a restart.
8. **Uncertainty:**
   - Only overrides that widen or shift bounds upward are tested. Overrides below the defaults (for example min < 2×tickTime) are not tested.
   - min > max, setting only one of the two bounds, the effect on existing sessions, and configuration through a config file are all untested.
   - Each test gets a fresh server, so leakage of overrides between tests is not exercised.
9. **Satisfying example:** min=20000, max=240000, request 100000 → 100000.
10. **Violating example:** min=20000, max=240000, request 120000 → 60000 (the old default max still applies).

## P4 — `toString()` does not throw on an open or a closed handle (weak)

1. **ID:** P4-TOSTRING-ROBUST
2. **Statement:** `ZooKeeper.toString()` returns normally both while connected and after `close()`.
3. **Preconditions:** a handle that connected successfully; the same setup as P1.
4. **Inputs and outputs:**
   - Input: handle state (connected or closed).
   - Output: normal return. The string content is not checked.
5. **Evidence:** none from an assertion. `LOG.info(zk.toString())` is called before and after `zk.close()` in each of the six cases; the code comments call this "make sure tostring works in both cases". An exception would fail the test.
6. **What the tests establish:** across six instances, `toString()` didn't throw in either state.
7. **Inferred generalization:** `toString()` is total over a handle's lifecycle states.
8. **Uncertainty:**
   - The string's content and format are unspecified.
   - States other than connected and closed (for example connecting, disconnected or expired) are untested.
   - Evidence comes from the absence of an exception, so this is the weakest property here.
9. **Satisfying example:** after `close()`, `toString()` returns some string.
10. **Violating example:** after `close()`, `toString()` throws `NullPointerException`.

---

## Notes

- **Merges:** P1 combines the in-range, below-min and above-max cases from both tests. P2 and P3 keep only what is specific to each test: where the bounds come from.
- **Shared implicit condition:** every case also needs the connection to succeed within the requested timeout (the `fail` in `createClient`). For example, the request of 3000 had to connect within 3000 ms even though it negotiated 6000. This is a test-harness constraint, not a spec of the server.
- **Scope of evidence:** six data points support each inferred rule. They are consistent with it but don't prove it.