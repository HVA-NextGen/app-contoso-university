---
name: characterization-tests
description: Pin the current behavior of legacy code with characterization (golden-master) tests before changing it. Use when a slice touches behavior that has no automated test, when building the safety net, or when asked to prove that behavior is preserved.
---

# Characterization tests

A characterization test records what the code **does today** – not what it should do – so
that later changes can be proven safe.

## Rules

1. Write the test against the **unchanged** code first and show it passes. A characterization
   test that never passed on the legacy code proves nothing.
2. Name each test after the behavior it pins, using the ID from
   `docs/modernization/01-discovery.md`, for example `BH03_uploadRejectsEmptyFile`.
3. Keep tests fast and deterministic: no real network, no wall-clock time, no random data
   without a fixed seed.
4. Replace external systems (storage, message brokers, databases, mail) with fakes or
   in-memory doubles at the narrowest seam that already exists. If you must add a seam
   (an interface or constructor parameter), keep it minimal and list it in the evidence file.
5. When legacy behavior looks wrong, pin it anyway, mark it with a `LEGACY-QUIRK:` comment
   that explains why, and list it in the evidence file. Fixing it is a separate slice.
6. Golden files (expected outputs) live next to the tests: `src/test/resources/golden/`
   (Java) or `tests/<Project>.Tests/Golden/` (.NET).
7. Tests that need containers (database, broker) are integration tests: tag them so the
   default build still runs without Docker (`@Tag("integration")` in JUnit 5,
   `[Trait("Category", "Integration")]` in xUnit).

## Java (Spring Boot)

- JUnit 5 with Mockito. Spring Boot 2.7 already brings both through `spring-boot-starter-test`.
- Web endpoints: `@WebMvcTest` with `MockMvc`; mock the service, storage and messaging beans.
- Avoid a full `@SpringBootTest` context that needs a real broker or database; if one already
  exists and fails without infrastructure, record it and give it a test profile with fakes.
- Message flows: assert on what is published (destination, payload fields), not on timing.

## .NET

- xUnit. Legacy .NET Framework projects: target `net48` and keep the test project buildable
  with MSBuild on Windows. After the upgrade, use `WebApplicationFactory` for HTTP-level tests.
- Prefer testing pure logic first (validation, paging, calculations), then controller actions
  with fake repositories.

## Report in the evidence file

A table: behavior ID | test name | file | passes on legacy code (yes/no) | notes.
