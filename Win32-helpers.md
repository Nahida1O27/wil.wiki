**[[WIL|Home]] Win32 helpers** assist with various functions and data types used by Win32.

## Usage

The Win32 helpers can be used by including the correct header file:

``` cpp
#include <wil/win32_helpers.h>
```

## String length constants

All string length constants are in the `wil` namespace and have type `size_t`.

| Name | Value | Meaning |
|-|-:|-|
| `max_path_segment_length` | 255 | Maximum length of a directory or file name. Does not include terminating null. |
| `max_path_length` | 259 | Maximum length of a `MAX_PATH` path. Does not include terminating null. |
| `max_extended_path_length` | 32743 | Maximum length of an extended path. Does not include terminating null. |
| `guid_string_buffer_length` | 39 | Size of buffer to hold a GUID string, including enclosing curly braces and terminating null. |
| `guid_string_length` | 38 | Length of a GUID string, including enclosing curly braces but not the terminating null. |

The unusual value for `max_extended_path_length` comes from the system limit of `0x7FFF` minus 24, where 24 is the length of the `\Device\HardDiskVolume#` prefix. If the path refers to the 10th through 99th hard disk volume, then the prefix grows to 25 characters, and the corresponding maximum length decreases by one.

## File time constants

The file time constants are in the `wil::filetime_duration` namespace. They are all `long long` and represent the number of `FILETIME` units (100ns) contained in various well-known durations.

| Name | Value |
|-|-:|
| `one_millisecond` | 10000 |
| `one_second`   | 10000000 |
| `one_minute`  | 600000000 |
| `one_hour`  | 36000000000 |
| `one_day`  | 864000000000 |

## File time helpers

The file time helpers are in the `wil::filetime` namespace.

* `unsigned long long to_int64(const FILETIME &ft)`  
  `FILETIME from_int64(unsigned long long i64)`
    - The conversion functions convert between a `FILETIME` structure (two 32-bit integers) and a 64-bit unsigned integer.

* `FILETIME add(_In_ FILETIME const &ft, long long delta)`
    - Adjusts the value in an existing `FILETIME` structure by the specified number of ticks.

* `bool is_empty(const FILETIME &ft)`
    - Returns `true` if the `FILETIME` is all zeros.

* `FILETIME get_system_time()`
    - Returns the system time as a `FILETIME`.

## Functions returning variable-sized strings

Many Win32 functions return a variable-sized string into a caller-provided buffer. The `AdaptFixedSizeToAllocatedResult` template function implements the common pattern of requesting the string into a buffer, retrying with a larger buffer if needed.

```cpp
template<typename string-type, size_t stackBufferLength = 256>
HRESULT AdaptFixedSizeToAllocatedResult(string_type& result, wistd::function<HRESULT(PWSTR, size_t, size_t*)> callback);
```

Calls the `callback` repeatedly with larger and larger buffers until it is able to produce the desired string. The buffer is then returned in the form of a `string_type`. Returns a COM error code on failure, in which case the `result` is left unchanged.

* `string_type` can be any type supported by [[string_maker]].
* `stackBufferLength` is the size of the stack buffer used by the initial query. Choose a value that is likely to be sufficient for most use cases, since that provides the shorter execution path where no retry is needed. 
* `callback` retrieves the string into the provided buffer and returns the actual or required size. It is usually passed as a lambda.

```cpp
HRESULT callback(PWSTR value, size_t valueLength, size_t* valueLengthNeededWithNul);
```

* `value` is a pointer to a buffer to be filled.
* `valueLength` is the size of the buffer, including the space for the null terminator.
* `valueLengthNeededWithNul` receives the required size of the buffer, including the space for the null terminator.

If the callback is able to read the entire string, then `valueLengthNeededWithNul` receives the exact size of the result string (including the null terminator), and the callback returns `S_OK`.

If the callback is not able to read the entire string due to the buffer being too small, then `valueLengthNeededWithNul` receives the size of the buffer to be used for the next iteration, and the callback returns `S_OK`. Most of the time, the Win32 function you are wrapping will give you a suggested size for the next iteration. Otherwise, you may need to use a heuristic, like `(std::max)(40, valueLength * 2)`, but taking care to avoid integer overflow.

If the callback is unable to obtain the string at all, then it returns a COM error code, which is propagated as the return value from `AdaptFixedSizeToAllocatedResult`. In this case, the value in `valueLengthNeededWithNul` is not used.

**Note**: The parameters used by `AdaptFixedSizeToAllocatedResult` do not follow the usual naming convention that `Length` is the length without the null terminator, and `Size` is the size including the null terminator. For that we apologize.

## Predefined adapters for functions that return variable-length strings

There is always a nonthrowing version of the adapter which returns an `HRESULT`. There is often also a throwing version that returns the resulting string.

```cpp
template<typename string_type, size_t stackBufferLength = 256>
HRESULT ExpandEnvironmentStringsW(_In_ PCWSTR input, string_type& result) WI_NOEXCEPT;

template<typename string_type = wil::unique_cotaskmem_string, size_t stackBufferLength = 256>
string_type ExpandEnvironmentStringsW(_In_ PCWSTR input);
```

Wrapper around `ExpandEnvironmentStringsW(input, buffer, bufferSize)`.

```cpp
template<typename string_type, size_t stackBufferLength = 256>
HRESULT SearchPathW(_In_opt_ PCWSTR path, _In_ PCWSTR fileName, _In_opt_ PCWSTR extension, string_type& result) WI_NOEXCEPT;

template<typename string_type = unique_cotaskmem_string, size_t stackBufferLength = 256>
string_type TrySearchPathW(_In_opt_ PCWSTR path, _In_ PCWSTR fileName, PCWSTR _In_opt_ extension);
```

Wrapper around `SearchPathW(path, fileName, extension, bufferSize, buffer, nullptr)`.

The `TrySearchPathW` version treats `ERROR_FILE_NOT_FOUND` as a success and produces an empty string.

```cpp
template<typename string_type, size_t stackBufferLength = 256>
HRESULT QueryFullProcessImageNameW(HANDLE processHandle, _In_ DWORD flags, string_type& result) WI_NOEXCEPT;
```

Wrapper around `QueryFullProcessImageNameW(processHandle, flags, buffer, &bufferSize)`.

```cpp
template<typename string_type>
HRESULT GetEnvironmentVariableW(_In_ PCWSTR key, string_type& result) WI_NOEXCEPT;

template<typename string_type = unique_cotaskmem_string>
string_type GetEnvironmentVariableW(_In_ PCWSTR key);

template<typename string_type>
HRESULT TryGetEnvironmentVariableW(_In_ PCWSTR key, string_type& result) WI_NOEXCEPT;

template<typename string_type = unique_cotaskmem_string>
string_type TryGetEnvironmentVariableW(_In_ PCWSTR key);
```

Wrapper around `GetEnvironmentVariableW(key, buffer, bufferSize)`.

The `TryGetEnvironmentVariableW` version treats `ERROR_ENVVAR_NOT_FOUND` as a success and produces an empty string.

```cpp
template<typename string_type, size_t initialBufferLength = 128>
HRESULT GetModuleFileNameExW(_In_opt_ HANDLE process, _In_opt_ HMODULE module, string_type& path);

template <typename string_type = unique_cotaskmem_string>
string_type GetModuleFileNameExW(HANDLE process, HMODULE module);

```

Wrapper around `GetModuleFileNameExW(process, module, buffer, bufferSize)`.

```cpp
template<typename string_type, size_t initialBufferLength = 128>
HRESULT GetModuleFileNameW(HMODULE module, string_type& path);

template<typename string_type = unique_cotaskmem_string>
string_type GetModuleFileNameW(HMODULE module);

template<typename string_type = unique_cotaskmem_string>
string_type GetModuleFileNameW(HMODULE module);
```

Wrapper around `GetModuleFileNameExW(nullptr, module, buffer, bufferSize)`.

```cpp
template<typename string_type, size_t stackBufferLength = 256>
HRESULT GetSystemDirectoryW(string_type& result) WI_NOEXCEPT;
```

Wrapper around `GetSystemDirectoryW(buffer, bufferSize)`.

## Choosing the right module/process path function

There are three functions for retrieving module and process paths. Each wraps a different Win32 API and is suited to different scenarios.

| Scenario | Function | Win32 API |
|-|-|-|
| Current process EXE path | `GetModuleFileNameW()` | `GetModuleFileNameW` |
| This DLL's own path | `GetModuleFileNameW(GetModuleInstanceHandle())` | `GetModuleFileNameW` |
| A specific HMODULE in the current process | `GetModuleFileNameW(hmod)` | `GetModuleFileNameW` |
| EXE path of another process | `QueryFullProcessImageNameW(process)` | `QueryFullProcessImageNameW` |
| A specific module in another process | `GetModuleFileNameExW(process, module)` | `GetModuleFileNameExW` |

### Examples

> **Note:** Using `std::wstring` as the template parameter requires `#include <wil/stl.h>`.

Get the current process EXE path:

```cpp
// As unique_cotaskmem_string (default)
auto path = wil::GetModuleFileNameW();

// As std::wstring (requires wil/stl.h)
auto path = wil::GetModuleFileNameW<std::wstring>();

// Nothrow version
wil::unique_cotaskmem_string path;
RETURN_IF_FAILED(wil::GetModuleFileNameW(nullptr, path));
```

Get the path of the DLL this code is compiled into:

```cpp
auto dllPath = wil::GetModuleFileNameW(wil::GetModuleInstanceHandle());
```

Get the EXE path of another process (requires only `PROCESS_QUERY_LIMITED_INFORMATION` access):

```cpp
wil::unique_process_handle process(
    OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pid));
auto exePath = wil::QueryFullProcessImageNameW<std::wstring>(process.get());
```

Get a specific module loaded in another process (requires `PROCESS_QUERY_INFORMATION | PROCESS_VM_READ`).
The HMODULE values come from `EnumProcessModules` or `CreateToolhelp32Snapshot`:

```cpp
wil::unique_process_handle process(
    OpenProcess(PROCESS_QUERY_INFORMATION | PROCESS_VM_READ, FALSE, pid));
HMODULE modules[1024];
DWORD needed;
if (EnumProcessModules(process.get(), modules, sizeof(modules), &needed))
{
    for (DWORD i = 0; i < (needed / sizeof(HMODULE)); i++)
    {
        auto name = wil::GetModuleFileNameExW<std::wstring>(process.get(), modules[i]);
    }
}
```

### Implementation notes

`GetModuleFileNameW` is a convenience wrapper that calls `GetModuleFileNameExW(nullptr, module, ...)`.
When the `process` parameter is `nullptr`, the implementation uses the Win32 `::GetModuleFileNameW` API
(which is significantly faster). When a process handle is provided, it uses `::GetModuleFileNameExW`.

### Performance considerations

For getting the current process EXE path, `GetModuleFileNameW` is ~30x faster than the alternatives
because it reads directly from the PEB of the current process rather than going through a process handle.
Prefer `GetModuleFileNameW(nullptr)` over `GetModuleFileNameExW(GetCurrentProcess(), nullptr)` or
`QueryFullProcessImageNameW(GetCurrentProcess())` when querying the current process.

## One-time initialization

The one-time-initialization helper function performs an action the first time it is called, and does nothing on subsequent calls.

```cpp
template<typename T>
HRESULT init_once_nothrow(_Inout_ INIT_ONCE& initOnce, T func, _Out_opt_ bool* callerCompleted = nullptr) WI_NOEXCEPT;
```

* `initOnce` is an `INIT_ONCE` structure that records whether initialization has already occurred.
* `func` is a functor which should have an `HRESULT operator()` method.
* `callerCompleted` is an optional parameter. If provided, it is set to `true` if the `func` was invoked successfully, and `false` if the `func` was not invoked at all or if its invocation failed.

If `func` returns a COM failure code, then that failure code is the return value of `init_once_nothrow` and the `initOnce` remains uninitialized. A subsequent call to `init_one_nothrow` with the same `initOnce` will attempt the initialization again.

Example:

```cpp
INIT_ONCE g_init{};
ComPtr<IFoo> g_foo;

HRESULT MyMethod()
{
    bool winner = false;
    RETURN_IF_FAILED(wil::init_once_nothrow(g_init, []
    {
        ComPtr<IFoo> foo;
        RETURN_IF_FAILED(::CoCreateInstance(..., IID_PPV_ARGS(&foo));
        RETURN_IF_FAILED(foo->Startup());
        g_foo = foo;
        return S_OK;
    }, &winner));
    if (winner)
    {
        RETURN_IF_FAILED(g_foo->Another());
    }
    return S_OK;
}
```

See [InitOnceExecuteOnce on MSDN](https://docs.microsoft.com/windows/desktop/api/synchapi/nf-synchapi-initonceexecuteonce) for more details.

```cpp
template<typename T> bool init_once_failfast(_Inout_  INIT_ONCE& initOnce, T&& func) WI_NOEXCEPT;
```

The `_failfast` version returns the `callerCompleted` value and fails fast if the initialization function fails.


```cpp
template<typename T> bool init_once(_Inout_  INIT_ONCE& initOnce, T func);
```

For the exception-based version, the `func` should have a `void operator()`, which reports failure by throwing an exception.

Example:

```cpp
INIT_ONCE g_init{};
ComPtr<IFoo> g_foo;
void MyMethod()
{
    bool winner = wil::init_once(g_init, []
    {
        ComPtr<IFoo> foo;
        THROW_IF_FAILED(::CoCreateInstance(..., IID_PPV_ARGS(&foo));
        THROW_IF_FAILED(foo->Startup());
        g_foo = foo;
    });
    if (winner)
    {
        THROW_IF_FAILED(g_foo->Another());
    }
}
```

```cpp
bool init_once_initialized(_Inout_  INIT_ONCE& initOnce) WI_NOEXCEPT;
```

Returns `true` if the `initOnce` structure has finished a successful initialization.

## Other helper functions

```cpp
template<typename string_type, size_t stackBufferLength = 256>
HRESULT ExpandEnvAndSearchPath(_In_ PCWSTR input, string_type& result) WI_NOEXCEPT;
```

Combination of `ExpandEnvironmentStringsW` followed by `SearchPathW`.

```cpp
HINSTANCE GetModuleInstanceHandle();
```

Returns a handle to the current module. This uses the `__ImageBase` special linker symbol.

```cpp
auto GetProcAddressByFunctionDeclaration(hinst, FunctionName)
```

The `GetProcAddressByFunctionDeclaration` macro provides type safety for `GetProcAddress` by casting the return value to match the function prototype of the provided function.

Example:

```cpp
auto sendMail = GetProcAddressByFunctionDeclaration(hinstMAPI, MAPISendMailW);
if (sendMail)
{
    sendMail(0, 0, pmm, MAPI_USE_DEFAULT, 0);
}
```

The `get_module_reference_for_thread()` method holds a reference to the module of its caller, and on destruction, frees the reference with `FreeLibraryAndExitThread`. This prevents the OS from unloading the DLL while a worker thread is running.

Example:

```cpp
wil::unique_handle myThread(::CreateThread(, [](auto&&...)
{
    auto dllRef = wil::get_module_reference_for_thread();
    // Do work here
    // On destruction, dllRef calls FreeLibraryAndExitThread for you
}));
```

## Debugging Helpers
`wil::WaitForDebuggerPresent()` can be used to streamline debugging workflows when the process being debugged is
not easily launched under the debugger. This includes processes launched by COM, or DLLs loaded in a surrogate process, remote debugging scenarios or processes launched with a special context that the debuggers launch feature can't re-create.

This behavior is controlled by a registry configuration 
```
HKLM\Software\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\<process file name>
    WaitForDebuggerPresent=1
```

`WaitForDebuggerPresent` is a `REG_DWORD` value, when missing or `0` means "don't wait" (execute normally), 
`1` means wait for the debugger and continue execution once it is attached. `2` means wait for the debugger, break here once attached (useful for setting break points before execution begins).

An optional parameter `useRegistryConfiguration`, when set to `false` causes the code to unconditionally wait for the debugger and not require the registry configuration.