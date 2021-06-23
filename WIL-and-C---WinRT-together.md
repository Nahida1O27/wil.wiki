[WIL](Home) and [C++/WinRT](https://docs.microsoft.com/windows/uwp/cpp-and-winrt-apis/)
are largely independent libraries which complement to each other, but they can integrate
at a few points.

To take advantage of WIL's integration with C++/WinRT, include
[`wil/cppwinrt.h`](https://github.com/microsoft/wil/blob/master/include/wil/cppwinrt.h),
the WIL header file for C++/WinRT integration,
_before_ any C++/WinRT header files:

```cpp
// good - WIL first
#include <wil/cppwinrt.h>
#include <winrt/base.h>

// bad - C++/WinRT first;
// some integration features may not be turned on
#include <winrt/base.h>
#include <wil/cppwinrt.h>
```

## Integration features

- WIL and C++/WinRT can understand each other's exceptions, so that
  a WIL exception can be caught by C++/WinRT code and vice versa.
  If you do not enable this, then each library will treat the other
  library's exceptions as "foreign". WIL fails fast on foreign exceptions.
  C++/WinRT converts all foreign exceptions to `E_FAIL`.

- WIL's [error handling helpers](Error-handling-helpers) can produce
  more useful log messages for uncaught C++/WinRT projected exceptions.

- The `unknwn.h` Windows SDK header file is included,
  so C++/WinRT will turn on its support for
  [consuming](https://docs.microsoft.com/en-us/windows/uwp/cpp-and-winrt-apis/consume-com)
  and [implementing classic COM interfaces](https://docs.microsoft.com/windows/uwp/cpp-and-winrt-apis/author-coclasses).
  * `inspectable.h` from the SDK is also included, so C++/WinRT
    will turn on its support for implementing [classic COM interfaces
    that nevertheless inherit from IInspectable](https://github.com/microsoft/xlang/pull/603),
    the parent of all Windows Runtime interfaces.

- WIL provides some small helper functions for [converting between C++/WinRT
  projection types and Windows Runtime ABI types](https://docs.microsoft.com/windows/uwp/cpp-and-winrt-apis/interop-winrt-abi):
  * Wrappers for `winrt::put_abi` and `winrt::get_abi` that return strongly
    typed ABI pointers rather than `void *`.
  * `wil::convert_from_abi` converts from an ABI-typed pointer to the equiavlent
    C++/WinRT projection object, just like the [`convert_from_abi` example 
    function](https://docs.microsoft.com/en-us/windows/uwp/cpp-and-winrt-apis/interop-winrt-abi#convert_from_abi-function)
    on docs.microsoft.com.