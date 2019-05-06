The **`safe_cast`** template library in
[WIL](https://github.com/Microsoft/wil/wiki/Home) is a set of
template functions that provide a standard way to perform potentially
unsafe integral casts. It should be used on narrowing casts, sign change
casts, or casts that involve `size_t` or other types whose size varies
based on target architecture.

Whether a cast is safe or potentially unsafe is determined at compile
time through SFINAE:

  - If a cast is determined to be unsafe, `safe_cast` wraps the
    appropriate integral cast defined in `intsafe.h`, checks the
    `HRESULT`, and handles the error case when the cast fails.
  - If a cast is known to always be safe, `safe_cast` will simply
    perform a `static_cast`.

There are three variants of `safe_cast`, differing on how they handle
failures from `intsafe`. Which to use depends on your project's error
handling model.

For implementation details, see
[`safecast.h`](https://github.com/Microsoft/wil/blob/master/include/wil/safecast.h).

# Usage

The `safe_cast` functions are defined in a header in WIL, to use in your
project add the below includes to the source file or precompiled header.

`#include <wil\safecast.h>`

All variants are defined in the `wil::` namespace.

## Fail Fast

`NewT safe_cast_failfast`<NewT>`(OldT val)`

If the `intsafe` conversion function returns a failed `HRESULT`,
`safe_cast_failfast` will failfast with the failed `HRESULT`.

## Exception

`NewT safe_cast`<NewT>`(OldT val)`

If the `intsafe` conversion function returns a failed `HRESULT`,
`safe_cast` will throw the failed HRESULT. Note, this variant is only
available if you have exceptions enabled and `WIL_ENABLE_EXCEPTIONS` is
defined.

## HRESULT (nothrows)

`NewT safe_cast_nothrows`<NewT>`(OldT val)`  
`HRESULT safe_cast_nothrows(OldT val, NewT &newVal)`

The one-parameter version is only valid when the conversion is known to
be safe; if it is used on an unsafe or potentially unsafe cast, the
compilation will fail and say to use the two-parameter version, which
returns the `HRESULT` from `intsafe`.

# Native wchar\_t

The `safe_cast` operations also add support for handling native
`wchar_t` conversions, which `intsafe` currently does not have.
According to MSDN, in Windows when `wchar_t` is a native type, it has a
value range that is the same as an `unsigned short` (0 to 65,535),
therefore it can be treated as an `unsigned short` in the calls to
`intsafe`. If the `safe_cast` is from a `wchar_t`, it is `static_cast`
to an `unsigned short` in the call to `intsafe`. If the `safe_cast` is
casting to a `wchar_t`, the result from `intsafe` is `static_cast` to a
`wchar_t` before being returned by `safe_cast`.
