**[[WIL|Home]] Windowing helpers** assist with various functions related to windowing.

## Usage

The windowing helpers can be used by including the correct header file:

```cpp
#include <wil/windowing.h>
```

## Enumerating windows
WIL provides helpers around the [EnumWindows](https://learn.microsoft.com/windows/win32/api/winuser/nf-winuser-enumwindows), [EnumThreadWindows](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-enumthreadwindows) and [EnumChildWindows](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-enumchildwindows) APIs:

These helpers are `wil::for_each_window`, `wil::for_each_thread_window`, and `wil::for_each_child_window`. They also have `nothrow` versions.

```cpp
    // lambda can return a bool
    wil::for_each_window_nothrow([](HWND hwnd) {
        return true;
    });

    // or not return anything
    wil::for_each_window_nothrow([](HWND hwnd) {
    });

    // or return an HRESULT and we'll stop if it's not S_OK
    wil::for_each_window_nothrow([](HWND hwnd) {
        return S_FALSE;
    });
```

These lambdas can be mutable. In the throwing case, any exception thrown by the lambda is captured and rethrown.