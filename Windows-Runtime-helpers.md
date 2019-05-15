In the `wil/winrt.h` header file,
[[WIL|Home]] provides helpers to facilitate consumption of C++/WinRT
at the ABI layer.

These helpers have been superseded by
[C++/WinRT](https://docs.microsoft.com/en-us/windows/uwp/cpp-and-winrt-apis/).
Prefer to use C++/WinRT in new code.

# Windows Runtime DateTime

The time helpers require that `<time.h>` be included before including `wil/winrt.h`.

## SecondsToStartOf1970

```C++
long long const SecondsToStartOf1970 = 0x2b6109100;
```

The number of seconds from the Windows Runtime epoch to January 1, 1970. The Winndows RUntime epoch is January 1, 1601.

## HundredNanoSecondsInSecond

```C++
long long const HundredNanoSecondsInSecond = 10000000LL;
```

The number of Windows Runtime time units per second. One Windows Runtime time unit is 100ns.

## DateTime\_to\_time\_t

```C++
__time64_t DateTime_to_time_t(DateTime dateTime);
```

Converts a Windows Runtime `DateTime` to a 64-bit C runtime (Unix-style) time value. The 64-bit C runtime time format has a larger range than the Windows Runtime `DateTime` format, but cannot represent fractional seconds. Fractional seconds are discarded in the conversion.

## time_t\_to\_DateTime

```C++
DateTime time_t_to_DateTime(__time64_t timeT);
```

Converts a 64-bit C runtime (Unix-style) time value to a Windows Runtime `DateTime`.

The result is undefined if the 64-bit C runtime time value represents a point in time that cannot be represented by a `DateTime` (approximate range 27,400 B.C.E to 29,000 C.E.).

# Windows Runtime strings

## HasEmbeddedNull

```C++
bool HasEmbeddedNull(_In_opt_ HSTRING value);
```

Returns `true` if the string contains an embedded null character.

## TwoPhaseHStringConstructor

The `TwoPhaseHStringConstructor` is a helper class for constructing `HSTRING` objects. It is movable but not copyable.

### Usage

```C++
// Preallocate space for a string of a specific length.
// The length does not include the null terminator.
auto stringConstructor = wil::TwoPhaseHStringConstructor::Preallocate(length);
RETURN_IF_NULL_ALLOC(stringConstructor.Get());

// Fill the buffer with exactly length characters.
RETURN_IF_FAILED(stream->Read(stringConstructor.Get(), stringConstructor.ByteSize(), &bytesRead));

// Validate stream contents: Sizes must match, preallocated null terminator must still be present.
RETURN_IF_FAILED(stringConstructor.Validate(bytesRead));

Microsoft::WRL::Wrappers::HString string;
string.Attach(stringConstructor.Promote());
```

### Details

**Constructors**

  - `static TwoPhaseHStringConstructor TwoPhaseHStringConstructor::Preallocate(UINT32 characterLength)` (factory)  
    Create a new `TwoPhaseHStringConstructor` that will eventually hold
    a string of `characterLength` characters (not counting the null terminator).

  - `TwoPhaseHStringConstructor(TwoPhaseHStringConstructor&& other)` (move constructor)  
    Transfer the state of a `TwoPhaseHStringConstructor` to a new object.

**Destructor**
  - `~TwoPhaseHStringConstructor`  
    It is acceptable to destruct the object without calling `Promote`.
    In that case, the construction of the `HSTRING` is abandoned.

**Methods**

  - `wchar_t* Get()`  
    Returns a pointer to the buffer into which the string should be generated.

  - `ULONG ByteSize() const`  
    Returns the size of the buffer in bytes.

  - `HRESULT Validate(ULONG bytesRead) const`  
    Validates that the number of bytes is equal to the size of the buffer,
    not including the null terminator.
    Also validates that the buffer's null terminator has not been corrupted.

    Calling `Validate()` is optional.
    
  - `HSTRING Promote()`  
    Construct the Windows Runtime `HSTRING` object from the information
    in the buffer. The caller is responsible for the lifetime of the resulting
    `HSTRING`. It is typically placed into an RAII type such as `wil::unique_hstring`.
    Once the string is promoted, the only thing you can do with the object
    is destruct it.

    The `Promote()` method fails fast on usage error,
    such as if the null terminator has been corrupted,
    or if you attempt to `Promote()` twice.

**Operators**
  - `operator PCWSTR() const`  
    Returns the buffer into which the string was generated.

## hstring\_less and hstring\_insensitive\_less

The `hstring_less` and `hstring_insensitive_less` structures perform
case-sensitive or case-insensitive (respectively) ordinal string comparisons
on `HSTRING` objects.

They are
[transparent](https://en.cppreference.com/w/cpp/utility/functional/less_void)
comparators
which permit more efficient use of `HSTRING`s as keys in associative
containers such as `std::set` and `std::map`.
Transparency permits looking up items using
any of the following:

* `HSTRING`
* `const Microsoft::WRL::Wrappers::HString&`
* `const Microsoft::WRL::Wrappers::HStringReference&`
* `const wil::unique_hstring&`
* `const wchar_t*` (null-terminated string, null pointer treated as empty string)
* `const std::string&` (if exceptions are enabled)

Note that the `const wchar_t*` version cannot be used to search for
strings with embedded nulls, because the embedded null will be
treated as a string terminator.

The `hstring_less` structure is used as the default `std::less`
comparator for `Microsoft::WRL::HString` and
`wil::unique_hstring`.

Examples:

```C++
std::map<Microsoft::WRL::HString, int, wil::hstring_less> map;

Microsoft::WRL::HString str = ...;
wil::unique_hstring uniqueStr = ...;
wchar_t buffer[...];

map.find(str);                  // Traditional lookup via Microsoft::WRL::HString
map.find(str.Get());            // Transparent lookup accepts HSTRING
map.find(uniqueStr);            // Transparent lookup accepts wil::unique_hstring
map.find(L"literal");           // Transparent lookup accepts const wchar_t*
map.find(buffer);               // Transparent lookup accepts wchar_t*
map.find(std::wstring(buffer)); // Transparent lookup accepts std::wstring
```

# Iterating over Windows Runtime collections

The `get_range` adapters permit use of
[range-based for loops](http://en.cppreference.com/w/cpp/language/range-for)
to iterate over Windows Runtime collections.

| Adapter              | Error model |
|----------------------|-------------|
| `get_range`          | Exceptions  |
| `get_range_nothrow`  | Error codes |
| `get_range_failfast` | Fail fast   |

Examples:

```C++
// assume collection is IVector<T>*, IVectorView<T>*, or IIterable<T>*

for (auto const& element : wil::get_range(collection) ...
for (auto const& element : wil::get_range_failfast(collection)) ...
for (auto const& element : wil::get_range_nothrow(collection)) ...
for (auto const& element : wil::get_range_nothrow(collection, &hr)) ...
```

In the case of `get_range_nothrow`, an optional `HRESULT*` parameter
receives the `HRESULT` that caused the iteration to stop.
If the iterator ran to completion successfully,
then the value will be `S_OK`.

**Warnings**

* It is the caller's responsibility to ensure that the
  collection lifetime extends to the completion of the `for` loop.
* If you use the `get_range` or `get_range_failfast`
  functions outside the above pattern,
  the collection's lifetime must be at least as long as the
  use of the iterators you obtain from `get_range`.
* Do not use `get_range_nothrow` outside the above pattern.
  The iterators produced by `get_range_nothrow` support
  range-based for loops, but nothing else.

```C++
extern Microsoft::WRL::ComPtr<IVector<T>> GetCollection();

// WRONG! The smart pointer returned by GetCollection() is temporary
// and will be destructed before the loop body runs.
for (auto const& element : wil::get_range(GetCollection().Get())) ...

// FIXED! Explicitly extend the lifetime of the collection.
auto collection = GetCollection();
for (auto const& element : wil::get_range(collection.Get())) ...

// WRONG! The smart pointer returned by GetCollections() is temporary
// and will be destructed while there are still active iterators.
auto range = wil::get_range(GetCollection().Get());
auto it = std::lower_bound(range.begin(), range.end(), value);

// FIXED! Explicitly extend the lifetime of the collection.
auto collection = GetCollection();
auto range = wil::get_range(collection.Get());
auto it = std::lower_bound(range.begin(), range.end(), value);

// WRONG! The iterators produced by get_range_nothrow
// are not general-purpose.
auto collection = GetCollection();
auto range = wil::get_range_nothrow(collection.Get());
auto it = std::lower_bound(range.begin(), range.end(), value);
```

# Windows Runtime asynchronous operations

These functions permit basic operations with Windows Runtime
asynchronous operations,
but they have been superseded by
[C++/WinRT](https://docs.microsoft.com/en-us/windows/uwp/cpp-and-winrt-apis/).
Prefer to use C++/WinRT and `co_await` to consume asynchronous operations.

## Running code when an asynchronous operation completes

| Function                     | Error model            |
|------------------------------|------------------------|
| `run_when_complete`          | Exceptions             |
| `run_when_complete_nothrow`  | Error codes            |
|                              | (no fail fast version) |

The general shape of the `run_when_complete` family of functions is

```C++
template<typename TAgility>
run_when_complete(operation, functor)
```

The `TAgility` can be explicitly specified as `Microsoft::WRL::FtmBase`
to specify that the functor can be called on any thread.
By default, the functor will be called back in the same apartment.

The `operation` can be one of the following types:

* `IAsyncAction*`
* `IAsyncActionWithProgress<TProgress>*`
* `IAsyncOperation<TResult>*`
* `IAsyncOperationWithProgress<TResult, TProgress>*`

The functor's `operator()` can take one of the following forms:

* `IAsyncAction*` and `IAsyncActionWithProgress<TProgress>*`
  - `HRESULT func(HRESULT hr);`
  - `void func(HRESULT hr);`
* `IAsyncOperation<TResult>*` and `IAsyncOperationWithProgress<TResult, TProgress>*`
  where `TResult` is an interface type
  - `HRESULT func(HRESULT hr, TResult* result);`
  - `void func(HRESULT hr, TResult* result);`
* `IAsyncOperation<TResult>*` and `IAsyncOperationWithProgress<TResult, TProgress>*`
  where `TResult` is a value type
  - `HRESULT func(HRESULT hr, TResult result);`
  - `void func(HRESULT hr, TResult result);`

The `hr` reports whether the asynchronous operation completed successfully.

The `result` (for `IAsyncOperation` and `IAsyncOperationWithProgress`)
is the result of the asynchronous operation.
If the result is an interface type, then `result` is an interface pointer.
If the result is a value type, then `result` is the value.
If the asynchronous operation failed, then `result` is meaningless.

If the functor returns an `HRESULT`, then that `HRESULT` is the return value
of the continuation.

If the functor returns `void`, then exceptions thrown by `THROW_IF_FAILED`
are caught and treated as the return value of the continuation.

The `run_when_complete` function throws an exception if the continuation
cannot be scheduled.

The `run_when_complete_nothrow` function returns an `HRESULT` specifying
whether the continuation was successfully scheduled.

```C++
template<typename TAgility = IUnknown, typename TFunc>
void run_when_complete(IAsyncAction* operation, TFunc&& func);

template<typename TAgility = IUnknown, typename TProgress, typename TFunc>
void run_when_complete(IAsyncActionWithProgress<TResult>* operation, TFunc&& func);

template<typename TAgility = IUnknown, typename TResult, typename TFunc>
void run_when_complete(IAsyncOperation<TResult>* operation, TFunc&& func);

template<typename TAgility = IUnknown, typename TResult, typename TProgress, typename TFunc>
void run_when_complete(IAsyncOperationWithProgress<TResult, TProgress>* operation, TFunc&& func);

template<typename TAgility = IUnknown, typename TFunc>
HRESULT run_when_complete_nothrow(IAsyncAction* operation, TFunc&& func) noexcept;

template<typename TAgility = IUnknown, typename TProgress, typename TFunc>
HRESULT run_when_complete_nothrow(IAsyncActionWithProgress<TResult>* operation, TFunc&& func) noexcept;

template<typename TAgility = IUnknown, typename TResult, typename TFunc>
HRESULT run_when_complete_nothrow(IAsyncOperation<TResult>* operation, TFunc&& func) noexcept;

template<typename TAgility = IUnknown, typename TResult, typename TProgress, typename TFunc>
HRESULT run_when_complete_nothrow(IAsyncOperationWithProgress<TResult, TProgress>* operation, TFunc&& func) noexcept;
```

## Waiting for an asynchronous operation to complete

These functions have been superseded by
[C++/WinRT](https://docs.microsoft.com/en-us/windows/uwp/cpp-and-winrt-apis/).
Prefer to use C++/WinRT and `get()` to consume asynchronous operations synchronously.

TODO

## Creating asynchronous operations

These functions have been superseded by
[C++/WinRT](https://docs.microsoft.com/en-us/windows/uwp/cpp-and-winrt-apis/).
Prefer to use C++/WinRT and `co_return` to produce asynchronous operations.

TODO: `make_synchronous_async_operation` and friends.

# Windows Runtime object construction

TODO: GetActivationFactory, ActivateInstance,

# Windows Runtime events

TODO: `unique_winrt_event_token_cx` and friends.
`WI_MakeUniqueWinRtEventTokenCx`
`WI_MakeUniqueWinRtStaticEventTokenCx`
