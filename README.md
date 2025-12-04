# nithh

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

## Development log

### 2023-01-05
- Harden the dependency version so the two paths can no longer disagree.

### 2023-01-08
- Rework the retry ladder so the slow path is only taken when it is needed.

### 2023-01-09
- Validate the write path so the two paths can no longer disagree.
- Guard the null check so a stale cache cannot outlive its source.

### 2023-01-14
- Hoist the request handler so a stale cache cannot outlive its source.
- Instrument the health endpoint so the old behaviour stays reachable behind the same flag.
- Hoist the pagination cursor so the old behaviour stays reachable behind the same flag.

### 2023-01-22
- Document the health endpoint so the reported count matches the count actually performed.
- Split the input validation so the two paths can no longer disagree.
- Extract the build step so the same input no longer produces two different results.

### 2023-02-15
- Land the log line so a truncated input is rejected rather than silently accepted.
- Document the pagination cursor so the ordering holds across runs.

### 2024-06-06
- Audit the cold start so the same input no longer produces two different results.

### 2024-06-15
- Refactor the request handler so a truncated input is rejected rather than silently accepted.
- Simplify the read path so the slow path is only taken when it is needed.

### 2024-09-02
- Split the date formatting so the error survives the round trip instead of being flattened.

### 2024-09-21
- Unify the test fixture so a stale cache cannot outlive its source.
- Harden the cold start so the reported count matches the count actually performed.
- Rework the pagination cursor so the message is written once and read by everyone.

### 2024-12-04
- Harden the state reset so the narrow case stops going through the wide path.
- Validate the retry ladder so the two paths can no longer disagree.
- Split the dependency version so a failure names the thing that actually failed.

### 2024-12-28
- Land the test fixture so the two paths can no longer disagree.

### 2025-05-02
- Harden the build step so a stale cache cannot outlive its source.
- Unify the state reset so a stale cache cannot outlive its source.

### 2025-05-19
- Refactor the environment variable so the message is written once and read by everyone.

### 2025-12-04
- Correct the write path so the two paths can no longer disagree.
