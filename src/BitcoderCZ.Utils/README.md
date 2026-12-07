# BitcoderCZ.Utils

Small utilities for .NET (`netstandard2.1`, `net9.0`, `net10.0`, Native AOT compatible).

## Installation

```sh
dotnet add package BitcoderCZ.Utils
```

## Features

- **`ThrowHelper`** — `[DoesNotReturn]` throw helpers (`ThrowArgumentException`, `ThrowArgumentNullException`, `ThrowArgumentOutOfRangeException`, `ThrowInvalidOperationException`, `ThrowKeyNotFound`, `ThrowDuplicateKey`, etc.) and `[AggressiveInlining]` guard methods with `[CallerArgumentExpression]`:
  - `ThrowIfNull`, `ThrowIfNullOrEmpty` (arrays, `ImmutableArray<T>`, collections)
  - `ThrowIfNegative`, `ThrowIfLessThan`, `ThrowIfGreaterThan`, `ThrowIfGreaterThanOrEqualToOrNegative`, `ThrowIfNotInRangeInclusive`
- **`ProgressReport` & `ProgressExtensions`** — `readonly record struct ProgressReport(double PercentComplete, string? StatusMessage)` with `IProgress<ProgressReport>` extensions:
  - `Complete(string? statusMessage = "Done")`
  - `WrapRange(double from, double to)` to map a sub-task's `0..1` progress onto a parent sub-range.

## Usage

```csharp
using BitcoderCZ.Utils;

void Process(int[] items, int index, IProgress<ProgressReport> progress)
{
    ThrowHelper.ThrowIfNullOrEmpty(items);
    ThrowHelper.ThrowIfGreaterThanOrEqualToOrNegative(index, items.Length);

    var step1 = progress.WrapRange(0.0, 0.5);
    step1.Complete("Loaded");

    progress.Complete();
}
```

## License

MIT — see [LICENSE](https://github.com/BitcoderCZ/MathUtils/blob/main/LICENSE).
