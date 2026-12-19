# Numeric and data rules

A value can have different representations in storage and during computation. For example, reading an 8-bit unsigned normalized component converts the stored integer to a floating-point value between 0 and 1. The conversion rules determine the value supplied to the operation. The arithmetic rules determine the precision of the result.

<a id="numeric-3-1"></a>

## Floating Point Rules

<a id="numeric-3-1-1"></a>

### Overview

Direct3D supports several different floating point representations for storage. Floating point computations in Shader programs and fixed function operations such as texture filtering or RenderTarget blending
follow the rules in this section for the floating point representation they use.

Operation-specific precision and conversion rules apply to [texture filtering](common-shader-internals.md#archive-7-18-16-2), [interpolator setup](rasterization.md#interpolator-precision), [depth clamping](output-merger.md#depth-clamp), [blending precision](output-merger.md#blending-precision), and [clear conversion](resource-operations.md#clear-conversion).

<a id="numeric-3-1-2"></a>

### Term: Unit-Last-Place (ULP)

One ULP is the smallest representable delta from one value in a numeric representation to an adjacent value. The absolute magnitude of this delta varies with the magnitude of the number in
the case of a floating point number. If, hypothetically, the result of an arithmetic operation were allowed to have a tolerance 1 ULP from the infinitely
precise result, this would allow an implementation that always truncated its result (without rounding), resulting in an error of at most one unit in the last (least significant) place in the
number representation. At the midpoint between two adjacent representable values, both endpoints meet the 0.5 ULP bound. Round to nearest even resolves this tie by choosing the endpoint with an even least significant bit.

<a id="floating-point-comparisons"></a>

### Floating-point comparisons

A comparison is unordered if either operand is NaN. Otherwise it is ordered. The ordered predicates `==`, `<`, `<=`, `>` and `>=` are false for unordered operands. The unordered not-equal predicate `!=` is true for unordered operands. Positive and negative zero compare equal.

<a id="floating-point-remainder"></a>

### Floating-point remainder

Floating-point remainder has the sign of the dividend. For example, the remainder of `-5.0` divided by `2.0` is `-1.0`.

<a id="numeric-3-1-3"></a>

### 32-bit Floating Point

<a id="numeric-3-1-3-1"></a>

<a id="partial-listing-of-honored-ieee-754-rules"></a>

#### FP32 rules and IEEE-754

Where IEEE-754 offers choices, some of the following rules select a single option. Refer to IEEE-754 for topics not mentioned.

- FP32 addition, subtraction and multiplication use round to nearest even. The result must be within 0.5 [ULP](#numeric-3-1-2) of the infinitely precise result.
- There is no support for floating point exceptions, status bits or traps.
- Unless otherwise specified for the operation, a NaN input produces a NaN output. The exact bit pattern
  of the NaN is not required to stay the same (unless the operation is a raw "mov" instruction which
  does not alter data at all.)
- The arithmetic rules in D3D10+ do not make any distinctions between "quiet" and "signaling" NaN values (QNaN vs SNaN). All "NaN" values are handled the same way.

##### Special arithmetic results

- Divide by 0 produces +/- INF, except 0/0 which results in NaN.
- log of (+/-) 0 produces -INF. log of a negative value (other than -0) produces NaN.
- rsq or sqrt of a negative number produces NaN. The exception is -0; sqrt(-0) produces -0, and rsq(-0) produces -INF.
- INF - INF = NaN
- (+/-)INF / (+/-)INF = NaN
- (+/-)INF \* 0 = NaN

##### Comparisons and selection

- The [comparisons](#floating-point-comparisons) EQ, GT, GE, LT, and LE return FALSE when either or both operands are NaN.
- Comparisons ignore the sign of 0 (so +0 equals -0).
- The comparison NE returns TRUE when either or both operands are NaN.
- Comparisons of any non-NaN value against +/- INF return the correct result.
- [min](#fp32-minimum-maximum)(x,NaN) == min(NaN,x) == x (same for max). This used to be a deviation from IEEE 754 but now aligns with IEEE-754-2019's minimumNumber and maximumNumber operations.
- If both inputs to min() or max() are NaN, any NaN is returned.

<a id="numeric-3-1-3-2"></a>

<a id="complete-listing-of-deviations-or-additional-requirements-vs-ieee-754"></a>

#### Additional FP32 requirements

<a id="shader-denorm-mode"></a>

##### Denormals and data movement

The FP32 denormal mode determines how shader arithmetic treats denormal inputs and results and how comparisons treat denormal operands.


Before Shader Model 6.2, FP32 shader arithmetic must flush denormal inputs and results to zero of the same sign. Starting with Shader Model 6.2, the compiler’s `-denorm` option selects the mode. DXIL records it in the [`fp32-denorm-mode` function attribute](dxil.md#function-attributes). The compiler defaults to `any`.

| Mode | FP32 shader behavior |
| --- | --- |
| `preserve` | Operations must use the denormal input value and preserve denormal results. |
| `ftz` | Operations must replace denormal inputs and results with zero of the same sign. |
| `any` | The implementation may preserve or flush denormal inputs and results. |

For example, let `d` be the smallest positive FP32 denormal. With `preserve`, `d + d` produces `2 * d`. With `ftz`, it produces `+0`.

[Minimum and maximum](#fp32-minimum-maximum) have a special rule for the selected operand when the comparison flushes denormals.

Native FP16 and FP64 arithmetic must preserve denormals in all three modes. The option does not change the minimum-precision model.



Data movement that performs no conversion must preserve the bits of the value in every mode. Examples include a [load](dxbc.md#inst_LD) without conversion, a move, a conditional move and a conditional swap. Multiplication by `1.0f` is arithmetic, so the denormal mode applies.

Fixed-function FP32 arithmetic flushes denormal inputs and results to zero of the same sign unless the operation specifies otherwise. Hardware may preserve or flush denormals supplied through state, such as viewport depth bounds or a sampler border color. [Format conversions](#numeric-3-2-2) follow their own rules.


##### Signed zero and arithmetic identities

Apply the [FP32 denormal rules](#shader-denorm-mode) to the inputs and results of `x * 1.0f`, `x / 1.0f`, `x + 0.0f` and `x - 0.0f`. Subject to those rules, each operation returns `x`, except that `-0 + 0` returns `+0`.

<a id="compound-arithmetic"></a>

##### Instructions that combine arithmetic operations

A single shader instruction can specify several arithmetic operations. For example, [`mad`](dxbc.md#inst_MAD) and [`FMad`](dxil.md#fmad) specify a multiplication followed by an addition. The implementation may round the product before adding or evaluate the multiply-add with a single rounding. A fused multiply-add, such as the double-precision [`Fma`](dxil.md#fma), rounds only the final result.

For an instruction such as multiply-add or a dot product ([`dp3`](dxbc.md#inst_DP3) or [`Dot3`](dxil.md#dot3)), the result must be at least as accurate as the least accurate permitted serial evaluation of its component operations for the given inputs. Each step of that reference evaluation has a tolerance of 0.5 ULP unless the operation specifies a relaxed tolerance.

If an intermediate result overflows or underflows, the implementation may saturate it to the appropriate extreme representable value of the output format or retain extra intermediate precision. With extra precision, the final result can fall back within the representable range.

NaN behavior must match a permitted serial evaluation of the component operations.

<a id="fp32-results"></a>

#### FP32 arithmetic results

For subtraction, negate the second operand and apply the addition rules. Adding opposite infinities produces NaN. Adding zeros of opposite signs produces `+0` in either operand order. Adding two negative zeros produces `-0`.

For multiplication and division, the sign bit of a non-NaN result is the exclusive OR of the operand sign bits, including for zero and infinity. Zero times infinity, zero divided by zero and infinity divided by infinity produce NaN. A finite value divided by infinity gives signed zero. A nonzero finite value divided by zero gives signed infinity.

The tables below show the flush-to-zero cases, assuming no overflow or underflow. Rows select `src0` and columns select `src1`. `F` denotes a finite normal number. Where a table lists `1.0` separately, use its specific row or column.

<a id="fp32-addition"></a>

##### Addition

| **src0     src1->** | **-inf** | **-F** | **-denorm** | **-0** | **+0** | **+denorm** | **+F** | **+inf** | **NaN** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **-inf** | -inf | -inf | -inf | -inf | -inf | -inf | -inf | NaN | NaN |
| **-F** | -inf | -F | src0 | src0 | src0 | src0 | +-F or +-0 | +inf | NaN |
| **-denorm** | -inf | src1 | -0 | -0 | +0 | +0 | src1 | +inf | NaN |
| **-0** | -inf | src1 | -0 | -0 | +0 | +0 | src1 | +inf | NaN |
| **+0** | -inf | src1 | +0 | +0 | +0 | +0 | src1 | +inf | NaN |
| **+denorm** | -inf | src1 | +0 | +0 | +0 | +0 | src1 | +inf | NaN |
| **+F** | -inf | +-F or +-0 | src0 | src0 | src0 | src0 | +F | +inf | NaN |
| **+inf** | NaN | +inf | +inf | +inf | +inf | +inf | +inf | +inf | NaN |
| **NaN** | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |

<a id="fp32-multiplication"></a>

##### Multiplication

| **src0   src1->** | **-inf** | **-F** | **-1.0** | **-denorm** | **-0** | **+0** | **+denorm** | **+1.0** | **+F** | **+inf** | **NaN** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **-inf** | +inf | +inf | +inf | NaN | NaN | NaN | NaN | -inf | -inf | -inf | NaN |
| **-F** | +inf | +F | -src0 | +0 | +0 | -0 | -0 | src0 | -F | -inf | NaN |
| **-1.0** | +inf | -src1 | +1.0 | +0 | +0 | -0 | -0 | -1.0 | -src1 | -inf | NaN |
| **-denorm** | NaN | +0 | +0 | +0 | +0 | -0 | -0 | -0 | -0 | NaN | NaN |
| **-0** | NaN | +0 | +0 | +0 | +0 | -0 | -0 | -0 | -0 | NaN | NaN |
| **+0** | NaN | -0 | -0 | -0 | -0 | +0 | +0 | +0 | +0 | NaN | NaN |
| **+denorm** | NaN | -0 | -0 | -0 | -0 | +0 | +0 | +0 | +0 | NaN | NaN |
| **+1.0** | -inf | src1 | -1.0 | -0 | -0 | +0 | +0 | +1.0 | src1 | +inf | NaN |
| **+F** | -inf | -F | -src0 | -0 | -0 | +0 | +0 | src0 | +F | +inf | NaN |
| **+inf** | -inf | -inf | -inf | NaN | NaN | NaN | NaN | +inf | +inf | +inf | NaN |
| **NaN** | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |

<a id="fp32-division"></a>

##### Division

Division may use `a / b` or `a * (1 / b)` subject to the [division accuracy requirements](#fp32-division-accuracy). For a large finite divisor (magnitude greater than approximately `8.5070592e+37`), the reciprocal can be denormal. Flushing that reciprocal to signed zero can change the result shown below. For example, dividing infinity by such a divisor can produce NaN instead of signed infinity.

| **src0    src1->** | **-inf** | **-F** | **-1.0** | **-denorm** | **-0** | **+0** | **+denorm** | **+1.0** | **+F** | **+inf** | **NaN** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **-inf** | NaN | +inf | +inf | +inf | +inf | -inf | -inf | -inf | -inf | NaN | NaN |
| **-F** | +0 | +F | -src0 | +inf | +inf | -inf | -inf | src0 | -F | -0 | NaN |
| **-denorm** | +0 | +0 | +0 | NaN | NaN | NaN | NaN | -0 | -0 | -0 | NaN |
| **-0** | +0 | +0 | +0 | NaN | NaN | NaN | NaN | -0 | -0 | -0 | NaN |
| **+0** | -0 | -0 | -0 | NaN | NaN | NaN | NaN | +0 | +0 | +0 | NaN |
| **+denorm** | -0 | -0 | -0 | NaN | NaN | NaN | NaN | +0 | +0 | +0 | NaN |
| **+F** | -0 | -F | -src0 | -inf | -inf | +inf | +inf | src0 | +F | +0 | NaN |
| **+inf** | NaN | -inf | -inf | -inf | -inf | +inf | +inf | +inf | +inf | NaN | NaN |
| **NaN** | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |

<a id="fp32-division-accuracy"></a>

###### Division accuracy

An implementation may compute `x / y` in two steps as `x * (1 / y)`. The reciprocal step must be accurate to 1 ULP and the multiplication to 0.5 ULP. A direct division must be at least as accurate as this two-step calculation. The [standalone shader reciprocal instruction](#fp32-roots-reciprocals) has a separate relative error bound.

<a id="fp32-functions"></a>

#### FP32 shader functions

The tables assume no overflow or underflow. Their denormal columns show the flush-to-zero cases. When the [FP32 denormal mode](#shader-denorm-mode) preserves a denormal input, use its actual value and the operation’s accuracy requirements. `F` denotes a finite value.

<a id="fp32-trigonometric"></a>

##### Sine, cosine and tangent

Angles are in radians. Sine, cosine and tangent accept any IEEE 32-bit floating-point value. For sine and cosine, the maximum absolute error is 0.0008 in the interval from `-100*Pi` to `+100*Pi`.

| Operation | -inf | -F | -denorm | -0 | +0 | +denorm | +F | +inf | NaN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sine | NaN | [-1 to +1] | -0 | -0 | +0 | +0 | [-1 to +1] | NaN | NaN |
| Cosine | NaN | [-1 to +1] | +1 | +1 | +1 | +1 | [-1 to +1] | NaN | NaN |
| Tangent | NaN | [-inf to +inf] | -0 | -0 | +0 | +0 | [-inf to +inf] | NaN | NaN |

<a id="fp32-inverse-trigonometric"></a>

##### Inverse trigonometric functions

The input to arccosine and arcsine should be in the range `[-1, 1]`.

| Operation | -inf | [-1,1] | -denorm | -0 | +0 | +denorm | +inf | NaN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Arccosine | NaN | [0,PI] | PI/2 | PI/2 | PI/2 | PI/2 | NaN | NaN |
| Arcsine | NaN | [-PI/2,+PI/2] | 0 | 0 | 0 | 0 | NaN | NaN |

| Operation | -inf | -F | -denorm | -0 | +0 | +denorm | +F | +inf | NaN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Arctangent | -PI/2 | (-PI/2,+PI/2) | 0 | 0 | 0 | 0 | (-PI/2,+PI/2) | PI/2 | NaN |

<a id="fp32-hyperbolic"></a>

##### Hyperbolic functions

| Operation | -inf | -F | -denorm | -0 | +0 | +denorm | +F | +inf | NaN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hyperbolic cosine | +inf | (1, +inf) | +1 | +1 | +1 | +1 | (1, +inf) | +inf | NaN |
| Hyperbolic sine | -inf | -F | 0 | 0 | 0 | 0 | +F | +inf | NaN |
| Hyperbolic tangent | -1 | -F | 0 | 0 | 0 | 0 | +F | +1 | NaN |

<a id="fp32-exponential-logarithm"></a>

##### Base-2 exponential and logarithm

The maximum relative error for the base-2 exponential is 2<sup>-21</sup>.

For the base-2 logarithm, the maximum absolute error is 2<sup>-21</sup> for inputs in `[0.5, 2]`. For positive inputs outside that interval, the maximum relative error is 2<sup>-21</sup>.

| Operation | -inf | -F | -denorm | -0 | +0 | +denorm | +F | +inf | NaN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Base-2 exponential | 0 | +F | 1 | 1 | 1 | 1 | +F | +inf | NaN |
| Base-2 logarithm | NaN | NaN | -inf | -inf | -inf | -inf | F | +inf | NaN |

<a id="fp32-roots-reciprocals"></a>

##### Square root, reciprocal square root and reciprocal

The square root has a tolerance of 1 ULP. The shader reciprocal and reciprocal square root each have a maximum relative error of 2<sup>-21</sup>.

| Operation | -inf | -F | -denorm | -0 | +0 | +denorm | +F | +inf | NaN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Square root | NaN | NaN | -0 | -0 | +0 | +0 | +F | +inf | NaN |
| Reciprocal square root | NaN | NaN | -inf | -inf | +inf | +inf | +F | +0 | NaN |
| Reciprocal | -0 | -F | -inf | -inf | +inf | +inf | +F | +0 | NaN |

<a id="fp32-rounding"></a>

##### Integral rounding and fractional part

Integral rounding returns a floating-point value. Rounding to nearest resolves a tie by choosing the even integer. Rounding toward negative infinity gives the floor. Rounding toward positive infinity gives the ceiling. Rounding toward zero discards the fractional part.

The fractional part of `x` is `x - floor(x)`.

| Operation | -inf | -F | -denorm | -0 | +0 | +denorm | +F | +inf | NaN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Integral rounding (all four modes) | -inf | -F | -0 | -0 | +0 | +0 | +F | +inf | NaN |
| Fractional part | NaN | [+0,1) | +0 | +0 | +0 | +0 | [+0,1) | NaN | NaN |

<a id="fp32-minimum-maximum"></a>

##### Minimum and maximum

For non-NaN operands, the minimum selects `a` if `a < b` and `b` otherwise. The maximum selects `a` if `a >= b` and `b` otherwise. The two comparisons select different operands on a tie, subject to the [signed-zero rules](#fp32-selection-signed-zero).

<a id="fp32-selection-signed-zero"></a>

An IEEE 754R rule is that min(-0,+0) == min(+0,-0) == -0,
and max(-0,+0) == max(+0,-0) == +0, which honor the sign, in contrast
to the comparison rules for signed zero (stated in [FP32 rules and IEEE-754](#numeric-3-1-3-1)). Direct3D recommends the
IEEE 754R behavior here, but it will not be enforced. It is permissible
for the result of comparing zeros to be dependent on the order of parameters,
using a comparison that ignores the signs.

If one operand is NaN, the result is the other operand. If both are NaN, the result is any NaN. With `preserve`, minimum and maximum compare denormals at their actual values and preserve a selected denormal. With `ftz` or before Shader Model 6.2, the comparison flushes denormals to signed zero, but the result may retain the selected operand’s original bits or flush it to signed zero.

| Minimum (`a` by row, `b` by column) | -inf | F | +inf | NaN |
| --- | --- | --- | --- | --- |
| -inf | -inf | -inf | -inf | -inf |
| F | -inf | a or b | a | a |
| +inf | -inf | b | +inf | +inf |
| NaN | -inf | b | +inf | NaN |

| Maximum (`a` by row, `b` by column) | -inf | F | +inf | NaN |
| --- | --- | --- | --- | --- |
| -inf | -inf | b | +inf | -inf |
| F | a | a or b | +inf | a |
| +inf | +inf | +inf | +inf | +inf |
| NaN | -inf | b | +inf | NaN |

<a id="numeric-3-1-4"></a>

### 64-bit (Double Precision) Floating Point

Double-precision shader operations require [`D3D12_FEATURE_DATA_D3D12_OPTIONS::DoublePrecisionFloatShaderOps`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options).

Double-precision floating-point support is optional. When supported, all of the following operations are required:

- Addition, multiplication, division, reciprocal, fused multiply-add, minimum and maximum.
- Equality, inequality, less-than and greater-than-or-equal comparisons.
- Data moves and conditional selection.
- Conversions in both directions between double precision and each of single-precision floating point, signed 32-bit integers and unsigned 32-bit integers.

When supported, double-precision instructions match IEEE 754R behavior requirements (with the exception of double precision reciprocal which
is permitted 1.0 ULP tolerance and the exact result if representable).

Support for generation of denormalized values is required for double-precision data (no flush-to-zero behavior). Likewise, instructions do not read denormalized data as a signed zero - they honor the denorm value.

<a id="fp64-results"></a>

#### FP64 arithmetic results

Double-precision division must be accurate to 0.5 ULP.

The following tables show the results for addition and multiplication, assuming neither overflow nor underflow occurs. `F` means a finite real number.

<a id="fp64-addition"></a>

##### Addition

| **src0     src1->** | **-inf** | **-F** | **-0** | **+0** | **+F** | **+inf** | **NaN** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **-inf** | -inf | -inf | -inf | -inf | -inf | NaN | NaN |
| **-F** | -inf | -F | src0 | src0 | +-F or +-0 | +inf | NaN |
| **-0** | -inf | src1 | -0 | +0 | src1 | +inf | NaN |
| **+0** | -inf | src1 | +0 | +0 | src1 | +inf | NaN |
| **+F** | -inf | +-F or +-0 | src0 | src0 | +F | +inf | NaN |
| **+inf** | NaN | +inf | +inf | +inf | +inf | +inf | NaN |
| **NaN** | NaN | NaN | NaN | NaN | NaN | NaN | NaN |

<a id="fp64-multiplication"></a>

##### Multiplication

| **src0   src1->** | **-inf** | **-F** | **-1.0** | **-0** | **+0** | **+1.0** | **+F** | **+inf** | **NaN** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **-inf** | +inf | +inf | +inf | NaN | NaN | -inf | -inf | -inf | NaN |
| **-F** | +inf | +F | -src0 | +0 | -0 | src0 | -F | -inf | NaN |
| **-1.0** | +inf | -src1 | +1.0 | +0 | -0 | -1.0 | -src1 | -inf | NaN |
| **-0** | NaN | +0 | +0 | +0 | -0 | -0 | -0 | NaN | NaN |
| **+0** | NaN | -0 | -0 | -0 | +0 | +0 | +0 | NaN | NaN |
| **+1.0** | -inf | src1 | -1.0 | -0 | +0 | +1.0 | src1 | +inf | NaN |
| **+F** | -inf | -F | -src0 | -0 | +0 | src0 | +F | +inf | NaN |
| **+inf** | -inf | -inf | -inf | NaN | NaN | +inf | +inf | +inf | NaN |
| **NaN** | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |

<a id="numeric-3-1-5"></a>

### 16-bit Floating Point

Several resource formats in Direct3D contain 16-bit representations of floating point numbers.

Format:

- 1 sign bit in MSB, (s)
- 5 bits of biased exponent, (e)
- 10 bits of fraction, (f), with an additional hidden bit

A float16 value, v, made from this format takes the following meaning:

- (a) if e == 31 and f != 0, then v is NaN regardless of s
- (b) if e == 31 and f == 0, then v = (-1)<sup>s</sup>\*infinity (signed infinity)
- (c) if 0 < e < 31, then v = (-1)<sup>s</sup>\*2<sup>(e-15)</sup>\*(1.f)
- (d) if e == 0 and f != 0, then v = (-1)<sup>s</sup>\*2<sup>(e-14)</sup>\*(0.f) (denormalized numbers)
- (e) if e == 0 and f == 0, then v = (-1)<sup>s</sup>\*0 (signed zero)

32-bit floating point rules also hold for 16-bit floating point numbers, adjusted for the specified bit layout.

The exceptions are:

- Precision: Individual arithmetic operations on 16-bit floating point numbers must produce a result that is the nearest representable value to
  an infinitely precise result (round to nearest even, per IEEE-754, applied to 16-bit values). Anywhere in the
  [32-bit floating point rules](#numeric-3-1-3) where 1 ULP tolerance is stated, the same rules apply for individual float16 operations, but with the 1 ULP tightened to 0.5 ULP.
- Denorms: 16-bit floating point numbers must preserve denorms.

<a id="native16"></a>

#### Native 16-bit shader execution

Native `float16_t` shader execution and binary16 resource storage both use the [16-bit representation](#numeric-3-1-5). Native 16-bit scalar types require Shader Model 6.2 or later, HLSL 2018 or later and `-enable-16bit-types`. Their device gate is [`D3D12_FEATURE_DATA_D3D12_OPTIONS4::Native16BitShaderOpsSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options4). In this mode `half` maps to `float16_t`, and 16-bit minimum-precision names map to their exact-width types. The native mode also enables `int16_t` and `uint16_t`.

Shader Model 6.9 requires native 16-bit shader operations.

Without this native mode, minimum-precision names use the [minimum-precision model](common-shader-internals.md#minimum-precision), and `half` maps to 32-bit `float`.

All intrinsics and arithmetic operations that support min16float/min16int also support float16/int16 types. For float16 operations, denormal numbers must be preserved.

Native FP16 arithmetic follows the [16-bit floating-point requirements](#numeric-3-1-5), not the [lowered minimum-precision float16 allowances](common-shader-internals.md#archive-7-20-2-2-1).

<a id="numeric-3-1-6"></a>

### 11-bit and 10-bit Floating Point

A single resource format in Direct3D, [`DXGI_FORMAT_R11G11B10_FLOAT`](#numeric-19-3-3), contains 11-bit and 10-bit representations of floating point numbers.

Format:

- No sign bit
- 5 bits of biased exponent. (e)
- 6 bits of fraction for an 11-bit format, 5 bits of fraction for a 10-bit format, with an additional hidden bit. (f)

A float11/float10 value, v, made from this format takes the following meaning:

- (a) if e == 31 and f != 0, then v is NaN
- (b) if e == 31 and f == 0, then v = +infinity
- (c) if 0 < e < 31, then v = 2<sup>(e-15)</sup>\*(1.f)
- (d) if e == 0 and f != 0, then v = 2<sup>(e-14)</sup>\*(0.f) (denormalized numbers)
- (e) if e == 0 and f == 0, then v = 0 (zero)

32-bit floating point rules also hold for 11-bit and 10-bit floating point numbers, adjusted for the specified bit layout.

The exceptions are:

- Precision: Operations on 10/11-bit floating point numbers must produce a result that is the nearest representable value to
  an infinitely precise result (round to nearest even, per IEEE-754, applied to 10/11-bit values). Anywhere in the
  [32-bit floating point rules](#numeric-3-1-3) where 1 ULP tolerance is stated, the same rules apply for 10/11-bit arithmetic,
  but with the 1 ULP tightened to 0.5 ULP.
- Denorms: 10/11-bit floating point numbers must preserve denorms.
- Sign: Since there is no sign bit, any operation that would result in a number less than zero clamps to zero before being stored in 11-bit or 10-bit float.

<a id="numeric-19-3-3"></a>

#### float11/float10 Floating Point Format: DXGI_FORMAT_R11G11B10_FLOAT

The [11-bit and 10-bit representations](#numeric-3-1-6) form the three independent, reduced-mantissa floating point channels of `DXGI_FORMAT_R11G11B10_FLOAT`.

![](../archive/images/d3d11/D3D11_3_R11G11B10_FLOAT.png)

<a id="numeric-19-3-2"></a>

### Shared Exponent Floating Point (RGBE)

[`DXGI_FORMAT_R9G9B9E5_SHAREDEXP`](formats.md#shared-exponent-support) uses one exponent for all three color channels. In contrast, each channel of [`DXGI_FORMAT_R11G11B10_FLOAT`](#numeric-19-3-3) has its own exponent. In RGBE, a large value in one channel can limit the precision available to the other two.

![](../archive/images/d3d11/D3D11_3_RGBE.png)

Each channel has an unsigned 9-bit fraction (`frac`) with no implied leading 1. The shared 5-bit exponent (`e`) has a bias of 15. The value of each channel is:

v = (0.frac)\*2<sup>(e-15)</sup>

The maximum channel value is 0.111111111<sub>2</sub> \* 2<sup>(31-15)</sup> = 65408. RGBE has no encodings for NaN or infinity. Every RGBE channel value is exactly representable in [16-bit floating point](#numeric-3-1-5), even when the encoded RGBE exponent is 31.

Conversions: [RGBE to FLOAT](#numeric-19-3-2-1) and [FLOAT to RGBE](#numeric-19-3-2-2).

<a id="numeric-3-2"></a>

## Data Conversion

<a id="numeric-3-2-1"></a>

### Overview

Format conversions and shader instructions have distinct conversion rules. For example, integer `trunc` discards high-order bits, `zext` zero-extends and `sext` sign-extends in [DXIL core operations](dxil.md#operations-via-instructions), whereas the [integer format width conversions](#numeric-3-2-3-9) through [narrowing and signedness conversions](#numeric-3-2-3-13) specify their own extension and clamping.

<a id="numeric-3-2-3-1"></a>

### Terminology

The following set of terms is used to characterize various integer format conversions.

| Term | Definition |
| --- | --- |
| SNORM | Signed normalized integer, meaning that for an n-bit 2's complement number, the maximum value means 1.0f (e.g. the 5-bit value 01111 maps to 1.0f), and the minimum value means -1.0f (e.g. the 5-bit value 10000 maps to -1.0f). In addition, the second-minimum number maps to -1.0f (e.g. the 5-bit value 10001 maps to -1.0f). There are thus two integer representations for -1.0f. There is a single representation for 0.0f, and a single representation for 1.0f. This results in a set of integer representations for evenly spaced floating point values in the range (-1.0f...0.0f), and also a complementary set of representations for numbers in the range (0.0f...1.0f) |
| UNORM | Unsigned normalized integer, meaning that for an n-bit number, all 0's means 0.0f, and all 1's means 1.0f. A sequence of evenly spaced floating point values from 0.0f to 1.0f are represented. e.g. a 2-bit UNORM represents 0.0f, 1/3, 2/3, and 1.0f. |
| SINT | Signed integer. 2's complement integer. e.g. a 3-bit SINT represents the integral values -4, -3, -2, -1, 0, 1, 2, 3. |
| UINT | Unsigned integer. e.g. a 3-bit UINT represents the integral values 0, 1, 2, 3, 4, 5, 6, 7 |
| FLOAT | A floating-point value in any of the representations defined by Direct3D. |
| SRGB | Similar to UNORM, in that for an n-bit number, all 0's means 0.0f and all 1's means 1.0f. However unlike UNORM, with SRGB the sequence of unsigned integer encodings between all 0's to all 1's represent a nonlinear progression in the floating point interpretation of the numbers, between 0.0f to 1.0f. Roughly, if this nonlinear progression, SRGB, is displayed as a sequence of colors, it would appear as a linear ramp of luminosity levels to an "average" observer, under "average" viewing conditions, on an "average" display. For complete detail, refer to the SRGB color standard, IEC 61966-2-1, at IEC (International Electrotechnical Commission) |

As [format name modifiers](formats.md#modifiers), these terms describe both the [layout of data in memory](formats.md#interpretation) and the conversion to perform in the transport path (potentially including filtering) between memory and a pipeline unit such as a shader.

<a id="numeric-19-1-2"></a>

<a id="data-invertability"></a>

### Data Invertibility

Consider a number expressed in some data format sitting in memory.

Suppose this number travels along the following path: First it is input into a Shader by a mechanism that does no
other transformation on the data (examples: sampling without filtering, or an Input Assembler fetch) except perhaps conversion
into a format compatible with the target Shader register. Then, the value is passed from Shader to Shader in the Pipeline unmodified.
Finally, this unmodified value sitting in a Shader is written back out to memory by a mechanism that does no other transformation on
it (i.e. blending disabled when rasterizing) except perhaps conversion to the output format.

Other examples of operations on read or write that qualify in this path are:

- blending disabled
- blending enabled when the source values for all written components remain unchanged by the blend. The [blend equation](output-merger.md#blend-factors) includes the destination term for addition and subtraction. Even a zero weight can propagate a NaN under the [blending precision rules](output-merger.md#blending-precision).
- point sampled texture read
- filtered texture read with texture coordinates precisely on a texel (weighted 1, with any other texels weighted 0)

Direct3D requires that for the path described, if the output data format is the same as the original input format, then the input and the
output data must be identical in memory.

> [!NOTE]
> [FP32 point sampling](common-shader-internals.md#point-sample-float32) may flush denormals. A read that performs that permitted flush is not a no-transformation round-trip path.

<a id="numeric-19-1-2-1"></a>

<a id="exceptions-to-data-invertability-requirements"></a>

#### Exceptions to Data Invertibility Requirements

- The SNORM data format (defined in [Terminology](#numeric-3-2-3-1), and conversions defined here: [SNORM -> FLOAT](#numeric-3-2-3-3), [FLOAT -> SNORM](#numeric-3-2-3-4))
  contains two encodings for -1.0f when converting from SNORM to float32. When converting from float32 back to SNORM, only one of the -1.0f encodings is achievable.
  As long as SNORM data is originally encoded in a form that does not use the "extra" -1.0f encoding (the minimum integer), Data Invertibility from SNORM to float32 and back
  is guaranteed.
- Data Invertibility holds for NaN, except that the exact bit pattern of NaN is not required to be maintained when round-trip data conversions are involved.

<a id="numeric-3-2-2"></a>

### Floating Point Conversion

Whenever a floating point conversion between different representations occurs,
including to/from non-floating point representations, the following rules apply.

#### Higher range to lower range

- Round-to-zero must be used during conversion to another float format. If the
  target is an integer or fixed point format, round-to-nearest-even must be used, unless
  the conversion is explicitly documented in the spec using another rounding behavior, such
  as round-to-nearest for [FLOAT->SNORM](#numeric-3-2-3-4), [FLOAT->UNORM](#numeric-3-2-3-6),
  [FLOAT->SRGB](#numeric-3-2-3-8). Other exceptions are the [ftoi](dxbc.md#inst_FTOI)
  and [ftou](dxbc.md#inst_FTOU) shader instructions, which use round-to-zero. Finally,
  the [float-to-fixed](#numeric-3-2-4-1) conversions used by the texture sampler and rasterizer
  have a specified tolerance measured in [ULP](#numeric-3-1-2) from an infinitely precise ideal.
- For source values greater than the dynamic range of a lower range target format (eg. a
  large 32-bit float value is written into a 16-bit float RenderTarget), the maximum
  representable (appropriately signed) value results, NOT including signed infinity
  (due to the specified round to zero).
- NaN in a higher range format must get converted to NaN representation in
  the lower range format if the NaN representation exists in the lower range
  format. If the lower format does not have a NaN representation, the result
  must be 0.
- INF in a higher range format must get converted to INF in
  the lower range format if available. If the lower format does not have an INF
  representation, it must be converted to the maximum value representable.
  The sign must be preserved if available in the target format.
- Denorm in a higher range format must get converted to the Denorm
  representation in the lower range format if available in the lower
  range format and the conversion is possible, otherwise the result is 0.
  The sign bit must be preserved if available in the target format.

#### Lower precision or range to higher precision or range

- NaN in a lower range format must get converted to the NaN representation in
  the higher range format if available in the higher range
  format. If the higher range format does not have a NaN representation, it must be
  converted to 0.
- INF in a lower range format must get converted to the INF representation in
  the higher range format if available in the higher range
  format. If the higher format does not have an INF representation, it must be
  converted to the maximum value representable (MAX\_FLOAT in that format). The sign
  must be preserved if available in the target format.
- Denorm in a lower range format must get converted to a normalized
  representation in the higher range format if possible, or else to a Denorm
  representation in the higher range format if the Denorm representation exists.
  Failing those, if the higher range format does not have a Denorm representation, it
  must be converted to 0. The sign must be preserved if available in the target format.
  For these format conversions, 32-bit float numbers count as a format without a Denorm representation. The separate [shader denormal mode](#shader-denorm-mode) applies to the specified arithmetic operations, not to this format-conversion rule.

<a id="explicit-native-fp16-casts"></a>

#### Native and packed FP16 conversions

Native DXIL [`FPTrunc` and `FPExt`](dxil.md#operations-via-instructions) convert between floating-point types. In contrast, DXIL [`LegacyF32ToF16`](dxil.md#legacyf32tof16) and DXBC [`f32tof16`](dxbc.md#inst_F32TOF16) put the FP16 encoding in bits 0–15 and clear bits 16–31. DXIL [`LegacyF16ToF32`](dxil.md#legacyf16tof32) and DXBC [`f16tof32`](dxbc.md#inst_F16TOF32) convert the FP16 encoding in bits 0–15 to FP32.

Explicit casts from FP32 to native FP16 use round-to-zero (RTZ). Finite values outside the FP16 range produce the appropriately signed maximum finite FP16 value (`+65504` or `-65504`), not infinity.

<a id="numeric-19-3-2-1"></a>

#### RGBE -> FLOAT Conversion

```
float scale = 2^((float)E[31:27] - 15)
float r = (float)(0.R[8:0])*scale
float g = (float)(0.G[17:9])*scale
float b = (float)(0.B[26:18])*scale
float a = 1.0f

Example: 32-bit value 0x999320c8
R = 011001000 = 0.390625f
G = 110010000 = 0.78125f
B = 001100100 = 0.1953125f
E = 10011 = 19.f

scale = 2^(19 - 15) = 16.f

Resulting rgba vector:
r = 0.390625*16 = 6.25
g = 0.78125*16 = 12.5
b = 0.1953125*16 = 3.125
a = 1.0
```

<a id="numeric-19-3-2-2"></a>

#### FLOAT -> RGBE Conversion

The following algorithm is used to convert from floating point to [RGBE](#numeric-19-3-2):

```
    sharedExponent =  max(redExponent, greenExponent, blueExponent); [note, these are treated as unbiased]

    foreach component {R,G,B}:

        convert fraction to 9 bits
        output fraction = (converted fraction) >> (sharedExponent - componentExponent)

        bias exponent (add 15) and store
```

- it is required that the exponent of the most significant channel be chosen as
  the shared exponent to ensure proper and consistent mapping of the color space.
- conversion from 32-bit and 16-bit floating point formats should be done with nearest
  even. Round to nearest is allowed
- There is no sign bit. All negative numbers must clamp to zero.
- values outside of the representable range (including INF) must saturate to RGBE range.

<a id="numeric-3-2-3"></a>

### Integer Conversion

<a id="numeric-3-2-3-2"></a>

#### Integer Conversion Precision

Unless otherwise specified, conversions between integer and floating-point representations must be exact. Floating-point arithmetic used in these conversions must produce results within 0.5 [ULP](#numeric-3-1-2) of the infinitely precise result.

<a id="integer-output-tolerance"></a>

##### FLOAT to SNORM, UNORM and SRGB

The conversions from FLOAT to [SNORM](#numeric-3-2-3-4), [UNORM](#numeric-3-2-3-6) and [SRGB](#numeric-3-2-3-8) permit a tolerance of 0.6f [ULP](#numeric-3-1-2) (on the integer side).
This means that after converting from float to integer scale, any value within 0.6f [ULP](#numeric-3-1-2)
of a representable target format value is permitted to map to that value. The conversion is nondecreasing across the range. Every representable output value is attainable. The [round-trip requirement](#numeric-19-1-2) excludes the [extra SNORM encoding](#numeric-19-1-2-1) of `-1.0f`.

Requiring exact (1/2 ULP) conversion precision is acknowledged to be too expensive.

<a id="numeric-3-2-3-3"></a>

#### SNORM -> FLOAT

Given an n-bit integer value representing the signed range [-1.0f to 1.0f],
conversion to floating-point is as follows:

- The most-negative value maps to -1.0f. e.g. the 5-bit value 10000 maps to -1.0f.
- Every other value is converted to a float (call it c), and then result = c / (2<sup>(n-1)</sup>-1).
  e.g. the 5-bit value 10001 is converted to -15.0f, and then divided by 15.0f, yielding
  -1.0f.

<a id="numeric-3-2-3-4"></a>

#### FLOAT -> SNORM

Given a floating-point number, conversion to an n-bit integer value representing the signed range
[-1.0f to 1.0f] is as follows:

- Suppose the starting value is c
- If c is NaN, the result is 0
- If c > 1.0f, including INF, it is clamped to 1.0f. If c < -1.0f, including -INF, it is clamped to -1.0f.
- Convert from float scale to integer scale: c = c \* (2<sup>n-1</sup>-1).
- Convert to [integer](#integer-output-tolerance):
  - If c >= 0, c = c + 0.5f, else, c = c - 0.5f.
  - Drop the decimal fraction, and the remaining floating point (integral) value is converted directly to an integer.

<a id="numeric-3-2-3-5"></a>

#### UNORM -> FLOAT

- The starting n-bit value is converted to float (0.0f, 1.0f, 2.0f, etc.) and then divided by (2<sup>n</sup>-1).

<a id="numeric-3-2-3-6"></a>

#### FLOAT -> UNORM

- Suppose the starting value is c
- If c is NaN, the result is 0
- If c > 1.0f, including INF, it is clamped to 1.0f. If c < 0.0f, including -INF, it is clamped to 0.0f.
- Convert from float scale to integer scale: c = c \* (2<sup>n</sup>-1).
- Convert to [integer](#integer-output-tolerance):
  - c = c + 0.5f.
  - Drop the decimal fraction, and the remaining floating point (integral) value is converted directly to an integer.

<a id="numeric-3-2-3-7"></a>

#### SRGB -> FLOAT

The following is the ideal SRGB to FLOAT conversion.

- Take the starting n-bit value, convert it to a float (0.0f, 1.0f, 2.0f, etc.); call this c.
- c = c \* (1.0f / (2<sup>n</sup>-1))
- If (c <= 0.04045f) then: result = c / 12.92f, else: result = ((c + 0.055f)/1.055f)<sup>2.4f</sup>

This conversion is permitted a tolerance of 0.5f [ULP](#numeric-3-1-2) (on the SRGB side).
The procedure for measuring this tolerance, given that it is relative to the SRGB side even though the result is a FLOAT, is to convert the
result back into SRGB space using the ideal FLOAT -> SRGB conversion specified in [FLOAT -> SRGB](#numeric-3-2-3-8), but WITHOUT the rounding to integer, and
taking the floating point difference versus the original SRGB value to yield the error. There are a couple of exceptions to this
tolerance, where exact conversion is required: 0.0f and 1.0f (the ends) must be exactly achievable.

<a id="numeric-3-2-3-8"></a>

#### FLOAT -> SRGB

The following is the ideal FLOAT -> SRGB conversion.

Assuming the target SRGB color component has n bits:

- Suppose the starting value is c
- If c is NaN, the result is 0
- If c > 1.0f, including INF, it is clamped to 1.0f. If c < 0.0f, including -INF, it is clamped to 0.0f.
- If (c <= 0.0031308f) then: c = 12.92f \* c, else: c = 1.055f \* c<sup>(1.0f/2.4f)</sup> - 0.055f
- Convert from float scale to integer scale: c = c \* (2<sup>n</sup>-1).
- Convert to [integer](#integer-output-tolerance):
  - c = c + 0.5f.
  - Drop the decimal fraction, and the remaining floating point (integral) value is converted directly to an integer.

<a id="numeric-3-2-3-9"></a>

#### SINT -> SINT (With More Bits)

To convert from SINT to an SINT with more bits, the MSB of the starting
number is "sign-extended" to the additional bits available in the target format.

<a id="numeric-3-2-3-10"></a>

#### UINT -> SINT (With More Bits)

To convert from UINT to an SINT with more bits, the number is copied
to the target format's LSBs and additional MSBs are padded with 0.

<a id="numeric-3-2-3-11"></a>

#### SINT -> UINT (With More Bits)

To convert from SINT to UINT with more bits: If negative, the value
is clamped to 0. Otherwise the number is copied to the target format's LSBs and additional MSBs are padded with 0.

<a id="numeric-3-2-3-12"></a>

#### UINT -> UINT (With More Bits)

To convert from UINT to UINT with more bits the number is copied to the target format's LSBs and additional MSBs are padded with 0.

<a id="numeric-3-2-3-13"></a>

#### SINT or UINT -> SINT or UINT (With Fewer or Equal Bits)

To convert from a SINT or UINT to SINT or UINT with fewer or equal bits (and/or change in signedness),
the starting value is simply clamped to the range of the target format.

<a id="numeric-3-2-4"></a>

### Fixed Point Integers

Fixed point integers are simply integers of some bit size that have an implicit decimal point
at a fixed location. The ubiquitous "integer" data type is a special case of a fixed point
integer with the decimal at the end of the number. Fixed point number representations are
characterized as: i.f, where i is the number of integer bits and f is the number of
fractional bits. e.g. 16.8 means 16 bits integer followed by 8 bits of fraction. The integer part is stored in 2's complement,
at least as defined here (though it can be defined equally for unsigned integers as well). The fractional
part is stored in unsigned form. The fractional part always
represents the positive fraction between the two nearest integral values, starting from
the most negative. Exact details of fixed point representation, and mechanics of conversion
from floating point numbers are provided in [Fixed-point conversions](#numeric-3-2-4-1).

Addition and subtraction operations on fixed point numbers are performed simply using standard
integer arithmetic, without any consideration for where the implied decimal lies. Adding
1 to a 16.8 fixed point number just means adding 256, since the decimal is 8 places in from
the least significant end of the number. Other operations such as multiplication, can be performed as
well simply using integer arithmetic, provided the effect on the fixed decimal is accounted for.
For example, multiplying two 16.8 integers using an integer multiply produces a 32.16 result.

Fixed point integer representations are used in a couple of places in Direct3D:

- Post-clipped vertex positions in the rasterizer are snapped to fixed point, to uniformly
  distribute precision across the RenderTarget area. Many rasterizer operations, including
  face culling as one example, occur on fixed point snapped positions, while other operations,
  such as attribute interpolator setup, use positions that have been converted back to floating point
  from the fixed point snapped positions.
- Texture coordinates for sampling operations are snapped to fixed point (after being scaled by
  texture size), to uniformly distribute precision across texture space, in choosing filter tap
  locations/weights. Weight values are converted back to floating point before actual filtering arithmetic
  is performed.

<a id="numeric-3-2-4-1"></a>

#### FLOAT -> Fixed Point Integer

The following is the general procedure for converting a floating point number n to a fixed point integer i.f,
where i is the number of (signed) integer bits and f is the number of fractional bits:

- Compute FixedMin = -2<sup>(i-1)</sup>
- Compute FixedMax = 2<sup>(i-1)</sup> - 2<sup>(-f)</sup>
- If n is a NaN, result = 0; if n is +Inf, result = FixedMax\*2<sup>f</sup>; if n is -Inf, result = FixedMin\*2<sup>f</sup>
- If n >= FixedMax, result = FixedMax\*2<sup>f</sup>; if n <= FixedMin, result = FixedMin\*2<sup>f</sup>
- Else compute n\*2<sup>f</sup> and convert to integer.

The fixed-point integer result has a single zero encoding.

Direct3D implementations are permitted 0.6f
[ULP](#numeric-3-1-2) tolerance in the integer result vs. the infinitely precise value n\*2<sup>f</sup> after the last step.

Specific choices of bit allocations for fixed point integers are listed in the places in the
specification where they are used.

The diagram depicts the ideal/reference float to fixed conversion
(including round-to-nearest-even), yielding 1/2 ULP accuracy to an infinitely precise result,
which is more accurate than required by the specified tolerance.

![Converting FP32 input 0xc5fffd0c to 16.8 fixed point gives -8192 + 94/256 = -8191.6328125.](images/float-to-fixed-point.png)

<a id="numeric-3-2-4-2"></a>

#### Fixed Point Integer -> FLOAT

Assume that the specific fixed point representation being converted to float
does not contain more than a total of 24 bits of information, no more than 23 bits of
which is in the fractional component. Suppose a given fixed point number, fxp, is in
i.f form (i bits integer, f bits fraction). The conversion to float is akin
to the following pseudocode:

```
float result = (float)(fxp >> f) +              // extract integer
               ((float)(fxp & (2^(f) - 1)) / (2^(f))); // extract fraction
```

Although the situation rarely, if ever arises, consider that a number that originates as
fixed point, gets converted to float32, and then gets converted back to fixed point will
remain identical to its original value. This holds provided that bit representation for the
fixed point number does not contain more information than can be represented in a float32. This
lossless conversion property does not hold when making the opposite round-trip, starting from
float32, moving to fixed-point, and back; indeed lossy conversion is in fact the "point" of
converting from float32 to fixed-point in the first place.

One final note on round-trip conversion. Observe that when the float32 number -2.75 is converted
to fixed-point, it becomes -3 +0.25, that is, the integer part is negative but the fixed point part,
considered by itself, is positive. When that is converted back to float32, it becomes -2.75 again,
since floating point stores negative numbers in sign-magnitude form, instead of in two's complement form.
