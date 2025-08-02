## Introduction

WIL include functionalities for implementing OOP COM server with just C++/WinRT. Below is an example of a complete server implementation:

### COM Server using COM classes
```
#define WINRT_CUSTOM_MODULE_LOCK
#include <wil/cppwinrt_notifiable_server_lock.h>
#include <wil/cppwinrt_register_com_server.h>

struct __declspec(uuid("eaaadc39-ab4b-47bf-9678-f14c1e947de8")) MyServer
    : winrt::implements<MyServer, IUnknown>
{
};

struct __declspec(uuid("265bdfe9-7a18-4767-84b9-ea5f956bb846")) MyServer2
    : winrt::implements<MyServer2, IUnknown>
{
};

int CALLBACK wWinMain(HINSTANCE, HINSTANCE, PWSTR, int) {
    wil::unique_event moduleEvent(wil::EventOptions::None);
    wil::notifiable_server_lock::instance().set_notifier([&]() {
        moduleEvent.SetEvent();
    });
    winrt::init_apartment();
    auto revoker = wil::register_com_server(wil::make_array_of_uuid<MyServer, MyServer2>());
    moduleEvent.wait();
    return 0;
}
```

### COM Server using WinRT classes
```
#define WINRT_CUSTOM_MODULE_LOCK
#include <wil/cppwinrt_notifiable_server_lock.h>
#include <wil/cppwinrt_register_com_server.h>
#include <winrt/MyServerNamespace.h>

int CALLBACK wWinMain(HINSTANCE, HINSTANCE, PWSTR, int) {
    wil::unique_event moduleEvent(wil::EventOptions::None);
    wil::notifiable_server_lock::instance().set_notifier([&]() {
        moduleEvent.SetEvent();
    });
    winrt::init_apartment();
    auto revoker = wil::register_com_server(wil::make_array_of_guid<MyServerNamespace::MyServer, MyServerNamespace::MyServer2>());
    moduleEvent.wait();
    return 0;
}
```

## Motivation

Even with C++/WinRT 2.0, online tutorials for implementing COM server still uses WRL, so much so that internal Microsoft engineers opened [this issue](https://github.com/microsoft/cppwinrt/issues/601) asking for a canonical support/implementation of COM server in C++/WinRT.

Although that issue had been closed, several examples in the discussion shows that C++/WinRT had always included necessary tools/customization points for implementing a COM server, it just lacks a higher level component connecting the dots.

WIL provides such components for connecting the dots.

## Usage

A complete COM server has two jobs:
1. Implementing class factory and registering of the factory
2. Synchronize its lifetime with outstanding objects

Include the following headers and `#define` for each of the job:
```
// Implement class factory and register the factory
#include <wil/cppwinrt_register_com_server.h>

// Synchronize server lifetime with outstanding objects
#define WINRT_CUSTOM_MODULE_LOCK
#include <wil/cppwinrt_notifiable_server_lock.h>
```

### API
#### Implement class factory and register the factory
```
template<typename... Types>
[[no_discard]] auto wil::register_com_server(wil::clsid_array<Ts...> const& clsids, DWORD context, DWORD flags);
```
Register multiple classes passed via `Types`. You must pass an array of CLSID(s) of `Types` via `clsids`. For your convenience, you can use `wil::make_array_of_uuid<Types>` for COM classes or `wil::make_array_of_guid<Types>` for WinRT classes. See [doc](#make_array_of) for more details

If any of the registration fails, the whole operation fails by throwing the underlying `winrt::hresult`.

You can customize the registration context and flags. Default is `CLSCTX_LOCAL_SERVER` and `REGCLS_MULTIPLEUSE` respectively.

If you explicitly pass in `REGCLS_SUSPENDED`, you must resume classes on your own.

And overload with just a single class and GUID is also provided, but you need to spell out the class type twice, one for the function call, another for `__uuidof` (COM class) or `winrt::guid_of` (WinRT class).

##### make_array_of
```
template <typename... Types>
constexpr auto make_array_of_uuid();

template <typename... Types>
constexpr auto make_array_of_guid();
```

WIL's `register_com_server` asks users to pass CLSIDs explicitly, but spelling out the GUID for each registered type can be cumbersome. 
`make_array_of_(uuid|guid)` are two convenience functions to help reduce the boilerplate.

If your implementation type specified `__declspec(uuid("$uuid")`, use `make_array_of_uuid`. Otherwise, if you type is a WinRT classes, use `make_array_of_guid`. Using `make_array_of_guid` with type that specified `__declspec(uuid("$uuid"))` would fail a static assert.

Note that you should be aware of the consequence of specifying a default interface that is not unique (e.g. `IStringable`).

#### Synchronize server lifetime with outstanding objects

1. First, define `WINRT_CUSTOM_MODULE_LOCK` and include `"wil/cppwinrt_notifiable_server_lock.h"`
2.
```
wil::notifiable_server_lock
```
TODO