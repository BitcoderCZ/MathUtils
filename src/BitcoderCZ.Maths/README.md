# BitcoderCZ.Maths

Lightweight 2D/3D vector and size value types for .NET (`netstandard2.1`, `net9.0`, `net10.0`, Native AOT compatible).

## Installation

```sh
dotnet add package BitcoderCZ.Maths
```

## Features

- **2D & 3D Vectors** (`BitcoderCZ.Maths.Vectors`): `byte2`/`3`, `sbyte2`/`3`, `short2`/`3`, `ushort2`/`3`, `int2`/`3`, `uint2`/`3`, `long2`/`3`, `ulong2`/`3`, `float2`/`3`, `double2`/`3`.
  - Arithmetic & scalar operators (`+`, `-`, `*`, `/`, `%`, unary `+`/`-`)
  - Component swizzling (`XY`, `YX`, `XYZ`, `ZXY`, etc.)
  - `Length`, `LengthSquared`, `Distance`, `Dot`, `Min`, `Max`, `Cross` (3D), `Normalized` (float/double)
  - Implicit/explicit conversions between vector types and `System.Numerics.Vector2` / `Vector3`
  - Grid index helpers on integer vectors: `ToIndex`, `ToIndexChecked`, `FromIndex`, `FromIndexChecked`, `InBounds`
- **Size Types** (`BitcoderCZ.Maths.Vectors`): `Size` (`int`), `SizeL` (`long`), `SizeF` (`float`) with `Width`/`Height`, arithmetic operators, and explicit conversions to/from `int2`/`long2`/`float2`.

## Usage

```csharp
using BitcoderCZ.Maths;
using BitcoderCZ.Maths.Vectors;

var pos = new int2(3, 4);
int index = pos.ToIndex(width: 16);
int2 back = int2.FromIndex(index, width: 16);

var dir = new float3(1f, 2f, 3f).Normalized();
var swizzled = dir.ZYX;
```

## License

MIT — see [LICENSE](https://github.com/BitcoderCZ/MathUtils/blob/main/LICENSE).
