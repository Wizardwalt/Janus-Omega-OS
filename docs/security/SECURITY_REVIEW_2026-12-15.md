# Janus Omega OS security review

**Review date:** 2026-12-15  
**Scope:** janus-web listener, WebSocket module execution, Lua demo APIs, and repository release claims.

## Findings fixed in this change

1. **Network exposure:** the web server previously bound to 0.0.0.0:5000 and exposed an unauthenticated WebSocket. It now binds to 127.0.0.1:5000 only. Remote access is not supported until authentication, authorization, TLS, origin validation, and rate limits are implemented.
2. **Synthetic success:** unknown Lua globals were automatically stubbed as successful. They now fail with an explicit unimplemented-capability error.
3. **False authorization:** the haptic confirmation stub previously returned true. It now returns false and explicitly states that no authorization was granted.
4. **False action completion:** core, advanced, final, legendary, and god-tier placeholders previously reported success. They now return status=unavailable and state that no operation was performed.
5. **Fake host/device output:** shell and ADB stubs previously returned invented device state and command results. They now return simulation-only messages; no host or device command is executed.
6. **Invented module results:** the category fallback output previously fabricated scan, forensics, network, and hardware results when a module produced no output. That fallback was removed.
7. **Unbounded demo scripts:** demo Lua now has a 16 MiB memory limit and an instruction budget to prevent a runaway script from consuming unbounded resources.

Legacy module execution is hard-disabled in this change. The dormant runner has loopback binding, a 16 MiB memory cap, and an instruction budget, but it cannot be enabled by environment variable. Re-enabling it requires a reviewed static allowlist and additional sandbox controls.

## Verified by new tests

- Server bind address is loopback.
- Unknown Lua capabilities fail closed.
- Placeholder capabilities do not report success.
- Infinite Lua loops are stopped by the instruction budget.

## Remaining release blockers

- No authentication, authorization, TLS, CSRF/session handling, or remote-access gateway exists for the web server. It must remain loopback-only.
- The ISO build still has a root auto-login path. It is a lab prototype, not a hardened production image.
- The 2,632 module entries have not been reviewed individually. Categories and names suggesting offensive network, mobile, radio, or device operations must remain disabled until each module has a documented lawful scope, safe simulation boundary, and independent test.
- Lua memory/instruction limits are development controls, not a complete sandbox certification. Module-level output limits, filesystem isolation, and per-capability permission checks still require work.
- No hardware, ADB, shell, radio, network, or external service integration was tested or enabled.

No production hardware, host commands, external network actions, secrets, or device state were accessed or modified during this review.
