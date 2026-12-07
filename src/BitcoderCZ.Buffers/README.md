# BitcoderCZ.Buffers

Inline-allocated buffers and collections for .NET (`netstandard2.1`, `net9.0`, `net10.0`, Native AOT compatible).

## Installation

```sh
dotnet add package BitcoderCZ.Buffers
```

## Types

- **`FixedArray<N><T>` / `IFixedArray<T>`** — Fixed-length value-type arrays stored inline (using `[InlineArray]` on .NET 8+). Generated for lengths `1–16`, `32`, `64`, `128`, `256`, `512`, and `1024`. Supports collection expressions, `AsSpan()`, `AsROSpan()`, `Swap()`, and ref enumeration.
- **`InlineList<TArray, TElement>`** — Mutable `struct` list (`IList<T>`, `IReadOnlyList<T>`) that stores up to `TArray`'s length inline with zero heap allocation and overflows to a `List<T>` when needed. Includes `GetRef()`, `Swap()`, `Sort()`, and `SequenceEqual()`.
- **`ImmutableInlineArray<TArray, TElement>`** — Immutable `readonly struct` (`IReadOnlyList<T>`) with inline storage and optional heap overflow. Supports `ImmutableInlineArray.Create` / `CreateRange`, non-mutating `Add`/`Insert`/`Remove`/`RemoveAt`, and `Builder` (`ToImmutable` / `DrainToImmutable`).

## Usage

```csharp
using BitcoderCZ.Buffers;

// Fixed-size inline array
FixedArray4<int> fixedArr = [1, 2, 3, 4];
Span<int> span = fixedArr.AsSpan();

// Inline list (no heap allocation for <= 8 items)
var list = new InlineList<FixedArray8<int>, int>();
list.Add(10);
list.Add(20);
list.Sort();

// Immutable inline array
var immutable = ImmutableInlineArray.Create<FixedArray4<int>, int>(1, 2, 3);
var updated = immutable.Add(4);
```

## License

MIT — see [LICENSE](https://github.com/BitcoderCZ/MathUtils/blob/main/LICENSE).
