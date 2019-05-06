**[WIL](https://github.com/Microsoft/wil/wiki/Home) WinRT and COM
wrappers** help you use COM pointers safely, just as though they were
`std` smart pointers like `std::unique_ptr`.

## Usage

The COM wrappers can be used by including the correct header file:

``` cpp
#include <wil/com.h>
```

## wil::com\_ptr\_t

Similar to WIL's [resource
wrappers](https://github.com/Microsoft/wil/wiki/RAII-resource-wrappers), the COM wrappers
you are expected to use are based off of a template class,
`wil::com_ptr_t`<T>, which serves as the basis for the WIL COM wrappers.
You should not need to to instantiate this class directly. Instead, use
one of the **Aliases** defined below.

``` cpp
template <typename T,
          typename err_policy = err_exception_policy>
class com_ptr_t;
```

### Template parameters

  - `T`  
    The underlying type being managed by the `com_ptr_t`. This is
    usually the name of a COM interface (no trailing `*`).
    Note that the behavior of the wrapper class is slightly different if
    `T` is `IAgileReference` or `IWeakReference`. See
    [`com_agile_ref`](#wil::com_agile_ref) and
    [`com_weak_ref`](#wil::com_weak_ref) below for details.

<!-- end list -->

  - `err_policy`  
    The error handling policy. See the aliases below.

### Aliases

The following aliases have been defined for the common error handling
policies.

| Alias                 | Policy                  | Description                                   |
| --------------------- | ----------------------- | --------------------------------------------- |
| `com_ptr`<T>          | `err_exception_policy`  | Throws exceptions on failure.                 |
| `com_ptr_nothrow`<T>  | `err_returncode_policy` | Returns `HRESULT` values to indicate failure. |
| `com_ptr_failfast`<T> | `err_failfast_policy`   | Terminates with a fast-fail on failure.       |
|                       |                         |                                               |

### API Reference

#### Member types

  - `result`  
    The function return result for the provided error policy. This is
    `void` for exceptions and fail-fast policies, and `HRESULT` for the
    return-code policy.

<!-- end list -->

  - `element_type`  
    The template type `T` being held by the `com_ptr_t`.

<!-- end list -->

  - `pointer`  
    A pointer to the template type `T` being held by the `com_ptr_t`. In
    other words, it is `T*`.

#### Constructors

  - `com_ptr_t()` (default constructor)  
    Constructs an empty wrapper.

<!-- end list -->

  - `com_ptr_t(nullptr)`  
    Constructs an empty wrapper.

<!-- end list -->

  - `com_ptr_t(T* ptr)`  
    Constructs an additional reference to the COM object represented by
    the raw pointer. If `ptr` is `nullptr`, then the constructed wrapper
    is empty.

<!-- end list -->

  - `com_ptr_t(const com_ptr_t<...>& other)` and `com_ptr_t(const
    Microsoft::WRL::ComPtr<...>& other)` (copy constructor)  
    Constructs an additional reference to the COM object represented by
    `other`. If the `other` is empty, then the constructed wrapper is
    also empty.
    The `other` can be any kind of `com_ptr_t` or `ComPtr`, provided the
    underlying element of the source is compatible with the target. For
    example, you can construct a `com_ptr_nothrow`<IUnknown> from a
    `com_ptr_failfast`<IStream> because `IStream*` can be converted to
    `IUnknown*`. The error handling policies do not need to match.

<!-- end list -->

  - `com_ptr_t(com_ptr_t<...>&& other)` and
    `com_ptr_t(Microsoft::WRL::ComPtr<...>&& other)` (move
    constructor)  
    Transfers ownership of the COM object from `other` to the
    constructed wrapper.
    The `other` can be any kind of `com_ptr_t` or `ComPtr`, provided the
    underlying element of the source is compatible with the target.

#### Destructor

  - `~com_ptr_t`  
    Releases the wrapped COM object.

#### Object management methods

  - `T* get() const`  
    Returns the wrapped COM object, or `nullptr` if the wrapper is
    empty.

<!-- end list -->

  - `void reset()`  
    Release the current COM object and leaves the wrapper empty.

<!-- end list -->

  - `void reset(nullptr)`  
    Release the current COM object and leaves the wrapper empty.

Note that there is no `reset(T* ptr)`. Use the assignment operator
instead.

  - `void attach(T* ptr)`  
    Release the current COM object and takes ownership of the provided
    raw pointer. If `ptr` is `nullptr`, then the wrapper is left empty.

<!-- end list -->

  - `T* detach()`  
    Returns the current COM object and makes the wrapper empty. It is
    the caller's responsibility to release the returned raw pointer if
    non-null.

<!-- end list -->

  - `T** addressof()`  
    Returns the address of the internal pointer without releasing the
    current COM object.
    Do not use this for `_Out_` parameters because it will leak the
    current COM object. For `_Out_` parameters, use the `&` operator,
    which releases the current COM object before returning the address.

<!-- end list -->

  - `T* const* addressof() const`  
    Const version of above. The returned pointer cannot be modified.

<!-- end list -->

  - `swap(com_ptr_t<T, ...>& other)` and
    `swap(Microsoft::WRL::ComPtr`<T>`& other)`  
    Swap pointers with another wrapper. The wrappers must wrap the same
    COM interface, but they can have different error policies. Also
    available as a free function for ADL purposes.

<!-- end list -->

  - `swap(com_ptr_t<T, ...>&& other)`and
    `swap(Microsoft::WRL::ComPtr`<T>`&& other)` (rvalue reference)  
    Swap pointers with another wrapper. The wrappers must wrap the same
    COM interface, but they can have different error policies.

#### COM type conversion methods

There are two families of conversion functions, `query` and `copy`.

The `query` methods require that the wrapper be non-empty. If the
wrapper is empty, the behavior is undefined. (Usually, you will crash on
a null pointer.)

The `copy` methods permit the wrapper to be empty, in which case the
result is also empty.

The `try_` prefix means that the function may fail. On failure, it
produces an empty wrapper, and returns `false` (if applicable).

Both the `query` and `copy` methods optimize the case where the source
COM type is the same as or can be converted to the destination COM type,
in which case it just copies the pointer calling `AddRef` and avoids the
call to `QueryInterface`.

All of the `query` and `copy` methods are `const`.

<table>
<thead>
<tr class="header">
<th><p>Direct</p></th>
<th><p>Try</p></th>
<th><p>Notes</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><code>com_ptr_t&lt;U&gt; query&lt;U&gt;()</code><br />
<code>com_ptr_t&lt;U&gt; copy&lt;U&gt;()</code><br />
see Note 1 below</p></td>
<td><p><code>com_ptr_t&lt;U&gt; try_query&lt;U&gt;()</code><br />
<code>com_ptr_t&lt;U&gt; try_copy&lt;U&gt;()</code></p></td>
<td><p>The returned <code>com_ptr_t&lt;U&gt;</code> has the same error policy as the original wrapper.</p></td>
</tr>
<tr class="even">
<td><p><code>result query_to(U** p)</code><br />
<code>result copy_to(U** p)</code></p></td>
<td><p><code>bool try_query_to(U** p)</code><br />
<code>bool try_copy_to(U** p)</code></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><code>result query_to(REFIID riid, void** ppv)</code><br />
<code>result copy_to(REFIID riid, void** ppv)</code></p></td>
<td><p><code>bool try_query_to(REFIID riid, void** ppv)</code><br />
<code>bool try_copy_to(REFIID riid, void** ppv)</code></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>If the query fails, reports failure according to the error policy.</p></td>
<td><p>Returns an empty wrapper or <code>false</code> if the query fails.</p></td>
<td></td>
</tr>
</tbody>
</table>

  - Note 1: `query` and `copy` cannot be used with return-code policy.

Typical usages for exception-based and fail-fast-based wrappers:

``` cpp
// throughout, com_ptr_failfast can be used in place of com_ptr

wil::com_ptr<IBaz> TryGetInnerBaz()
{
    wil::com_ptr<IBar> bar = ...;

    // Requires that bar be non-empty.
    auto foo = bar.query<IFoo>();

    auto baz = foo->TryGetBaz();

    return baz;
}

// The above could be simplified to

wil::com_ptr<IBaz> TryGetInnerBaz()
{
    wil::com_ptr<IBar> bar = ...;

    // Requires that bar be non-empty.
    return bar.query<IFoo>()->TryGetBaz();
}

void Example()
{
    wil::com_ptr<IBar> bar = ...;
    auto foo = bar.try_query<IFoo>();
    if (foo)
    {
        foo->Method();
    }
}
```

Typical usages for return-code-based wrappers:

``` cpp
HRESULT TryGetInnerBaz(_COM_Outptr_ IBaz** result)
{
    *result = nullptr;

    wil::com_ptr_nothrow<IBar> bar = ...;

    // Requires that bar be non-empty.
    wil::com_ptr_nothrow<IFoo> foo;
    RETURN_IF_FAILED(bar.query_to(&foo));

    wil::com_ptr_nothrow<IBaz> baz;
    RETURN_IF_FAILED(foo->TryGetBaz(&baz));

    // Use copy_to because baz might be empty.
    RETURN_IF_FAILED(baz.copy_to(result));

    return S_OK;
}

HRESULT Example()
{
    wil::com_ptr_nothrow<IBar> bar = ...;
    auto foo = bar.try_query<IFoo>();
    if (foo)
    {
        foo->Method();
    }

    wil::com_ptr_nothrow<IBaz> baz;
    RETURN_IF_FAILED(bar.try_query_to(&baz));
    baz->Method();

    return S_OK;   
}
```

#### Operators

  - `operator=(nullptr)`  
    Releases the current COM object and leaves the wrapper empty.

<!-- end list -->

  - `operator=(T* ptr)`  
    Releases the current COM object and creates an additional reference
    to the COM object represented by the raw pointer.

<!-- end list -->

  - `operator=(const com_ptr_t<...>& other)` and `operator=(const
    Microsoft::WRL::ComPtr<...>& other)`  
    Releases the current COM object and creates an additional reference
    to the COM object represented by `other`.
    The `other` can be any kind of `com_ptr_t` or `ComPtr`, provided the
    underlying element of the source is compatible with the target. For
    example, you can construct a `com_ptr_nothrow`<IUnknown> from a
    `com_ptr_failfast`<IStream> because `IStream*` can be converted to
    `IUnknown*`. The error handling policies do not need to match.

<!-- end list -->

  - `operator=(com_ptr_t<...>&& other)` and
    `operator=(Microsoft::WRL::ComPtr<...>&& other)` (move assignment)  
    Releases the current COM object and transfers ownership of the COM
    object from `other` to the wrapper.
    The `other` can be any kind of `com_ptr_t` or `ComPtr`, provided the
    underlying element of the source is compatible with the target.

<!-- end list -->

  - `T** operator&()`  
    Releases the current COM object and returns the address of the
    internal pointer.
    To obtain the address of the internal pointer without releasing the
    COM object (in the rare case of an `_Inout_` parameter), use the
    `addressof` method.

<!-- end list -->

  - `operator bool()`  
    Returns `true` if there is a current COM object, or `false` if the
    wrapper is empty.

<!-- end list -->

  - `T* operator->() const`  
    Returns the wrapped COM object pointer. This crashes if the wrapper
    is empty.

<!-- end list -->

  - `T& operator*() const`  
    Dereferences the wrapped COM object. This crashes if the wrapper is
    empty.

<!-- end list -->

  - `==`, `!=`, `<`, `<=`, `>`, `>=` comparison operators  
    These perform comparison on the underlying raw pointers. The left
    and right sides can have different error policies, and the
    underlying pointers need only be convertible. For example, you can
    compare a `com_ptr`<IUnknown> with a `ComPtr`<IStream>. You can also
    compare for equality and inequality with raw pointers and with
    `nullptr`.

### wil::com\_ptr\_t vs Microsoft::WRL::ComPtr

wil::com\_ptr\_t supports exceptions and failfast that enables concise
use like this.

`someObj.query`<ISomeInterface>`()->CallMethod();`

ComPtr only supports error codes. If you are using exceptions or desire
failfast behavior, the choice is clear. If you are converting to
exceptions use wil::com\_ptr. If you are HRESULT-based and the code
already uses WRL ComPtr, you can continue to use it. If you are
HRESULT-based and the code is new prefer using wil::com\_ptr\_nothrow in
new code.

## Free functions with com\_ptr-like behavior

  - `T* com_raw_ptr(anything)`  
    Extracts the underlying raw pointer. `anything` can be a raw
    pointer, a `com_ptr_t`<T>, a `WRL::ComPtr`<T>, or a C++/CX `T^` hat
    pointer. (For C++/CX hat pointers, the raw pointer is always
    `IInspectable*`.)

<table>
<thead>
<tr class="header">
<th><p>Direct</p></th>
<th><p>Try</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><code>com_ptr&lt;U&gt; com_query&lt;U&gt;(anything)</code><br />
<code>com_ptr_failfast&lt;U&gt; com_query_failfast&lt;U&gt;(anything)</code><br />
(no nothrow version)</p></td>
<td><p><code>com_ptr&lt;U&gt; try_com_query&lt;U&gt;(anything)</code><br />
<code>com_ptr_failfast&lt;U&gt; try_com_query_failfast&lt;U&gt;(anything)</code><br />
<code>com_ptr_nothrow&lt;U&gt; try_com_query_nothrow&lt;U&gt;(anything)</code></p></td>
</tr>
<tr class="even">
<td><p><code>com_ptr&lt;U&gt; com_copy&lt;U&gt;(anything)</code><br />
<code>com_ptr_failfast&lt;U&gt; com_copy_failfast&lt;U&gt;(anything)</code><br />
(no nothrow version)</p></td>
<td><p><code>com_ptr&lt;U&gt; try_com_copy&lt;U&gt;(anything)</code><br />
<code>com_ptr_failfast&lt;U&gt; try_com_copy_failfast&lt;U&gt;(anything)</code><br />
<code>com_ptr_nothrow&lt;U&gt; try_com_copy_nothrow&lt;U&gt;(anything)</code></p></td>
</tr>
<tr class="odd">
<td><p><code>void com_query_to(anything, U** p)</code><br />
<code>void com_query_to_failfast(anything, U** p)</code><br />
<code>HRESULT com_query_to_nothrow(anything, U** p)</code></p></td>
<td><p><code>bool try_com_query_to(anything, U** p)</code><br />
<code>bool try_com_query_to_failfast(anything, U** p)</code><br />
<code>bool try_com_query_to_nothrow(anything, U** p)</code></p></td>
</tr>
<tr class="even">
<td><p><code>void com_copy_to(anything, U** p)</code><br />
<code>void com_copy_to_failfast(anything, U** p)</code><br />
<code>HRESULT com_copy_to_nothrow(anything, U** p)</code></p></td>
<td><p><code>bool try_com_copy_to(anything, U** p)</code><br />
(no fastfail version)<br />
(no nothrow version)</p></td>
</tr>
<tr class="odd">
<td><p><code>void com_query_to(anything, REFIID riid, void** ppv)</code><br />
<code>void com_query_to_failfast(anything, REFIID riid, void** ppv)</code><br />
<code>HRESULT com_query_to_nothrow(anything, REFIID riid, void** ppv)</code></p></td>
<td><p><code>bool try_com_query_to(anything, REFIID riid, void** ppv)</code><br />
<code>bool try_com_query_to_failfast(anything, REFIID riid, void** ppv)</code><br />
<code>bool try_com_query_to_nothrow(anything, REFIID riid, void** ppv)</code></p></td>
</tr>
<tr class="even">
<td><p><code>void com_copy_to(anything, REFIID riid, void** ppv)</code><br />
<code>void com_copy_to_failfast(anything, REFIID riid, void** ppv)</code><br />
<code>HRESULT com_copy_to_nothrow(anything, REFIID riid, void** ppv)</code></p></td>
<td><p><code>bool try_com_copy_to(anything, REFIID riid, void** ppv)</code><br />
(no fastfail version)<br />
(no nothrow version)</p></td>
</tr>
</tbody>
</table>

These are free function versions of the query and copy methods. They
take anything that `com_raw_ptr` accepts as the first parameter and
behave the same as the corresponding query and copy methods. These
functions are handy if you have a raw pointer in hand and want to
perform a COM operation on it.

## C++/CX helpers

  - `Object^ wil::cx_object_from_abi(anything)`  
    Takes anything that `com_raw_ptr` accepts, converts it to
    `IInspectable*`, and then to `Object^`.

<!-- end list -->

  - `U^ wil::cx_safe_cast<U>(anything)`  
    Takes anything that `com_raw_ptr` accepts, converts it to
    `IInspectable*`, and then to `Object^`, and then `safe_cast`s it to
    `U^`.

<!-- end list -->

  - `U^ wil::cx_dynamic_cast<U>(anything)`  
    Takes anything that `com_raw_ptr` accepts, converts it to
    `IInspectable*`, and then to `Object^`, and then `dynamic_cast`s it
    to `U^`.

## wil::com\_agile\_ref

The `wil::com_agile_ref` family of classes is an alias for
`com_ptr<IAgileReference>`, with differences noted
below.

| Class                    | Equivalent to                       | Description                                          |
| ------------------------ | ----------------------------------- | ---------------------------------------------------- |
| `com_agile_ref`          | `com_ptr<IAgileReference>`          | `IAgileReference` wrapper which throws on error.     |
| `com_agile_ref_failfast` | `com_ptr_failfast<IAgileReference>` | `IAgileReference` wrapper which fails fast on error. |
| `com_agile_ref_nothrow`  | `com_ptr_nothrow<IAgileReference>`  | `IAgileReference` wrapper which returns error codes. |
|                          |                                     |                                                      |

The `com_agile_ref` wrapper class differs from a regular `com_ptr` in
that the `query` and `copy` methods operate on the target of the agile
reference, rather than on the agile reference itself. In other words,
they use `IAgileReference::Resolve` rather than
`IUnknown::QueryInterface`. Every `query` and `copy` operation results
in a resolve operation; there is no short-circuit like there is for
regular `com_ptr`s.

Additional free function helpers to assist with using `com_agile_ref`
objects:

| Query family                                                          | Copy family                                                          | Description                                          |
| --------------------------------------------------------------------- | -------------------------------------------------------------------- | ---------------------------------------------------- |
| `com_agile_ref com_agile_query(anything)`                             | `com_agile_ref com_agile_copy(anything)`                             | Returns a throwing `com_agile_ref`.                  |
| `com_agile_ref_failfast com_agile_query_failfast(anything)`           | `com_agile_ref_failfast com_agile_copy_failfast(anything)`           | Returns a fail-fast `com_agile_ref_failfast`.        |
| `HRESULT com_agile_query_nothrow(anything, IAgileReference** result)` | `HRESULT com_agile_copy_nothrow(anything, IAgileReference** result)` | Returns an error-code based `com_agile_ref_nothrow`. |
| `anything` must not be a null pointer or empty wrapper.               | `anything` can be a null pointer or empty wrapper.                   |                                                      |
|                                                                       |                                                                      |                                                      |

The `anything` parameter can be anything that `com_raw_ptr` accepts, and
the agile reference wraps the COM interface that `anything` represents.

In the case of the copy functions, it is legal to pass a null pointer or
empty wrapper, in which case the function succeeds with an empty agile
reference (for `com_agile_copy` and `com_agile_copy_failfast`) or
succeeds with a null pointer (for `com_agile_copy_nothrow`).

All of the above functions accept an optional `AgileReferenceOptions`
final parameter. If omitted, it defaults to `AGILEREFERENCE_DEFAULT`.
One final free function:

  - `bool is_agile(anything)`  
    Determines whether the object is agile, by querying it for
    `IAgileObject`. The `anything` parameter can be anything that
    `com_raw_ptr` accepts, and it may not be a null pointer or empty
    wrapper.

## wil::com\_weak\_ref

The `wil::com_weak_ref` family of classes is an alias for
`com_ptr<IWeakReference>`, with differences noted
below.

| Class                   | Equivalent to                      | Description                                         |
| ----------------------- | ---------------------------------- | --------------------------------------------------- |
| `com_weak_ref`          | `com_ptr<IWeakReference>`          | `IWeakReference` wrapper which throws on error.     |
| `com_weak_ref_failfast` | `com_ptr_failfast<IWeakReference>` | `IWeakReference` wrapper which fails fast on error. |
| `com_weak_ref_nothrow`  | `com_ptr_nothrow<IWeakReference>`  | `IWeakReference` wrapper which returns error codes. |
|                         |                                    |                                                     |

The `com_weak_ref` wrapper class differs from a regular `com_ptr` in
that the `query` and `copy` methods operate on the target of the weak
reference, rather than on the weak reference itself. In other words,
they use `IWeakReference::Resolve` rather than
`IUnknown::QueryInterface`. Every `query` and `copy` operation results
in a resolve operation; there is no short-circuit like there is for
regular `com_ptr`s.

If the target of the weak reference has been destroyed, then the
operation fails with `E_NOT_SET`. Note that this is different from how
COM itself reports failure, which is `RPC_E_DISCONNECTED`.

The object from which you obtain a weak reference must implement
`IInspectable`.

These free function helpers assist with creating `com_weak_ref`
objects:

| Query family                                                         | Copy family                                                         | Description                                         |
| -------------------------------------------------------------------- | ------------------------------------------------------------------- | --------------------------------------------------- |
| `com_weak_ref com_weak_query(anything)`                              | `com_weak_ref com_weak_copy(anything)`                              | Returns a throwing `com_weak_ref`.                  |
| `com_weak_ref_failfast com_weak_query_failfast(anything)`            | `com_weak_ref_failfast com_weak_copy_failfast(anything)`            | Returns a fail-fast `com_weak_ref_failfast`.        |
| `HRESULT com_weak_query_nothrow(anything, IAgileReference** result)` | `HRESULT com_weak_copy_nothrow(anything, IAgileReference** result)` | Returns an error-code based `com_weak_ref_nothrow`. |
| `anything` must not be a null pointer or empty wrapper.              | `anything` can be a null pointer or empty wrapper.                  |                                                     |
|                                                                      |                                                                     |                                                     |

The `anything` parameter can be anything that `com_raw_ptr` accepts.

In the case of the copy functions, it is legal to pass a null pointer or
empty wrapper, in which case the function succeeds with an empty weak
reference (for `com_weak_copy` and `com_weak_copy_failfast`) or succeeds
with a null pointer (for `com_weak_copy_nothrow`).

## Object creation helpers

  - The `Class` type must support `__uuidof`.
  - The `dwClsContext` parameter is optional and defaults to
    `CLSCTX_INPROC_SERVER`.

<table>
<thead>
<tr class="header">
<th><p>Error policy</p></th>
<th><p>CoCreateInstance helper</p></th>
<th><p>CoGetClassObject helper</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><code>err_exception_policy</code><br />
Throws on failure.</p></td>
<td><p><code>com_ptr</code><Interface><code> CoCreateInstance&lt;Class, Interface&gt;(DWORD dwClsContext)</code><br />
<code>com_ptr</code><IUnknown><code> CoCreateInstance</code><Class><code>(DWORD dwClsContext)</code></p></td>
<td><p><code>com_ptr</code><Interface><code> CoGetClassObject&lt;Class, Interface&gt;(DWORD dwClsContext)</code><br />
<code>com_ptr</code><IUnknown><code> CoGetClassObject</code><Class><code>(DWORD dwClsContext)</code></p></td>
</tr>
<tr class="even">
<td><p><code>err_failfast_policy</code><br />
Fails fast on failure.</p></td>
<td><p><code>com_ptr_failfast</code><Interface><code> CoCreateInstanceFailFast&lt;Class, Interface&gt;(DWORD dwClsContext)</code><br />
<code>com_ptr_failfast</code><IUnknown><code> CoCreateInstanceFailFast</code><Class><code>(DWORD dwClsContext)</code></p></td>
<td><p><code>com_ptr_failfast</code><Interface><code> CoGetClassObjectFailFast&lt;Class, Interface&gt;(DWORD dwClsContext)</code><br />
<code>com_ptr_failfast</code><IUnknown><code> CoGetClassObjectFailFast</code><Class><code>(DWORD dwClsContext)</code></p></td>
</tr>
<tr class="odd">
<td><p><code>err_returncode_policy</code><br />
Returns empty on failure.</p></td>
<td><p><code>com_ptr_nothrow</code><Interface><code> CoCreateInstanceNoThrow&lt;Class, Interface&gt;(DWORD dwClsContext)</code><br />
<code>com_ptr_nothrow</code><IUnknown><code> CoCreateInstanceNoThrow</code><Class><code>(DWORD dwClsContext)</code></p></td>
<td><p><code>com_ptr_nothrow</code><Interface><code> CoGetClassObjectNoThrow&lt;Class, Interface&gt;(DWORD dwClsContext)</code><br />
<code>com_ptr_nothrow</code><IUnknown><code> CoGetClassObjectNoThrow</code><Class><code>(DWORD dwClsContext)</code></p></td>
</tr>
</tbody>
</table>

## Stream helpers

Parameters are typed as follows:

  - `ISequentialStream* stream`, must not be null.
  - `void* dest`, must be `size` bytes.
  - `const void* source`, must be `size` bytes.
  - `unsigned long size`, size of `dest` or `source` buffer in bytes.
  - `long long distance`, relative position in the stream.
  - `unsigned long long position`, absolute position in the stream
    (relative to stream start).
  - `unsigned long origin`, A
    [`STREAM_SEEK`](https://msdn.microsoft.com/en-us/library/windows/desktop/aa380359\(v=vs.85\).aspx)
    value which describes how the `distance` should be interpreted.
  - `ISequentialStream* sourceStream` and `ISequentialStream*
    targetStream` for the stream copying methods.
  - `unsigned long long amount`, number of bytes to copy.

All of the helper functions wrap a single call to the underlying COM
stream. If a read, write, or copy operation produces a partial result,
they do not loop internally to read, write, or copy the remaining data.

The `_nothrow` version is the same as the throwing version, except that
it returns `HRESULT` and the return value (if any) of the throwing
version is an explicit final output parameter of the same type as the
return value of the throwing
version.

| Throwing version                                               | Nonthrowing version                                  | Note |
| -------------------------------------------------------------- | ---------------------------------------------------- | ---- |
| `void something(...)`                                          | `HRESULT something(...)`                             |      |
| `ReturnType something(...)`                                    | `HRESULT something_nothrow(..., ReturnType* result)` |      |
| `HRESULT something_nothrow(..., ReturnType* result = nullptr)` | Final parameter is optional.                         |      |

| Function             | Description                                                                                           |
| -------------------- | ----------------------------------------------------------------------------------------------------- |
| `unsigned long`      | `stream_read_partial(stream, dest, size)`                                                             |
| `HRESULT`            | `stream_read_partial_nothrow(stream, dest, size, unsigned long* result)`                              |
| `void`               | `stream_read(stream, dest, size)`                                                                     |
| `HRESULT`            | `stream_read_nothrow(stream, dest, size)`                                                             |
| `void`               | `stream_read(stream, T* dest)`                                                                        |
| `HRESULT`            | `stream_read_nothrow(stream, T* dest)`                                                                |
| `void`               | `stream_write(stream, source, size)`                                                                  |
| `HRESULT`            | `stream_write_nothrow(stream, source, size)`                                                          |
| `void`               | `stream_write(stream, const T* source)`                                                               |
| `HRESULT`            | `stream_write_nothrow(stream, const T* source)`                                                       |
| `unsigned long long` | `stream_size(stream)`                                                                                 |
| `HRESULT`            | `stream_size_nothrow(stream, unsigned long long* result)`                                             |
| `unsigned long long` | `stream_seek(stream, distance, origin)`                                                               |
| `HRESULT`            | `stream_seek_nothrow(stream, distance, origin, unsigned long long* result = nullptr)`                 |
| `unsigned long long` | `stream_set_position(stream, position)`                                                               |
| `HRESULT`            | `stream_set_position_nothrow(stream, position, unsigned long long* result = nullptr)`                 |
| `unsigned long long` | `stream_seek_from_current_position(stream, distance)`                                                 |
| `HRESULT`            | `stream_seek_from_current_position_nothrow(stream, distance, unsigned long long* result = nullptr)`   |
| `unsigned long long` | `stream_get_position(stream)`                                                                         |
| `HRESULT`            | `stream_get_position_nothrow(stream, unsigned long long* result)`                                     |
| `void`               | `stream_reset(stream)`                                                                                |
| `HRESULT`            | `stream_reset_nothrow(stream)`                                                                        |
| `unsigned long long` | `stream_copy_bytes(sourceStream, targetStream, amount)`                                               |
| `HRESULT`            | `stream_copy_bytes_nothrow(sourceStream, targetStream, amount, unsigned long long* result = nullptr)` |
| `unsigned long long` | `stream_copy_all(sourceStream, targetStream)`                                                         |
| `HRESULT`            | `stream_copy_all_nothrow(sourceStream, targetStream, unsigned long long* result = nullptr)`           |
| `void`               | `stream_copy_exact(sourceStream, targetStream, amount)`                                               |
| `HRESULT`            | `stream_copy_exact_nothrow(sourceStream, targetStream, amount)`                                       |

Note 1: Fails with `HRESULT_FROM_WIN32(ERROR_INVALID_DATA)` if the
number of bytes transferred is not equal to the number of bytes
requested. Note that this failure code is thrown even for incomplete
writes, which is misleading because there is nothing wrong with the data
being written; the problem is that the stream is full.

## String stream helpers

| Function                  |
| ------------------------- |
| `void`                    |
| `HRESULT`                 |
| `unique_cotaskmem_string` |
| `HRESULT`                 |

The `stream_write_string` functions write a counted string to the
stream. The format is a 16-bit character count, followed by that many
16-bit values. No null terminator is appended. This is the same format
used by the `IStream_WriteStr` function.

The `characterCount` is typically `wcslen(sourceString)`, but can be
less if you need to write only a portion of the string.

If the `characterCount` exceeds 65535, a fail-fast exception is raised,
even for the `_nothrow` version.

The `stream_read_string` functions read a string written by
`stream_write_string`. The returned string must be freed with
`CoTaskFreeMemory`.

The optional `options` parameter controls how zero-length strings are
returned.

| Option                                               | Description                                                    |
| ---------------------------------------------------- | -------------------------------------------------------------- |
| `wil::empty_string_options::returns_empty` (default) | zero-length strings are returned as an allocated empty string. |
| `wil::empty_string_options::returns_null`            | zero-length strings are returned as `nullptr`.                 |

## stream\_position\_saver

The `stream_position_saver` class remembers the position of the optional
stream at construction and restores the stream position when it is
destructed.

The `stream_position_saver` is said to be *empty* if it does not have a
captured position. An empty `stream_position_saver` does nothing when
destructed.

Example
usage:

``` cpp
// On error, restore the stream position to where it was when we started.
// That way, somebody else can try to read the stream.
auto saver = wil::stream_position_saver(stream);

auto header = wil::stream_read<MY_HEADER>(stream);
if (header.signature != MY_HEADER_SIGNATURE)
{
    // Reject the stream. The "saver" will restore the position.
    THROW_HR(HRESULT_FROM_WIN32(ERROR_INVALID_DATA));
}

// We are happy with the stream.
// Cancel the restoration of the stream position.
saver.dismiss(); 
```

The `stream_position_saver` can be moved but not copied. Moving a
`stream_position_saver` transfers the obligation to restore the stream
position to the moved-to object. The moved-from object becomes empty.

**Constructor**

  -   
    `stream_position_saver(IStream* stream)`
    Captures the position of the stream for future restoration. Throws
    if the position of the stream cannot be obtained. The `stream` can
    be `nullptr`, in which case no position is saved.

**Destructor**

  - `~stream_position_saver`  
    Restores the saved position of the stream, if nonempty. If the
    attempt to restore the stream position fails, an error is logged but
    execution continues.

**Methods**

  - `void update()`  
    Update the saved position to match the current position of the
    stream. Throws if the position cannot be obtained. Crashes if the
    `stream_position_saver` is empty.

<!-- end list -->

  - `unsigned long long position()`  
    Returns the captured position. Returns a garbage value if the
    `stream_position_saver` is empty.

<!-- end list -->

  - `void reset()`  
    Restores the saved position of the stream. Throws if the position
    cannot be restored. The `stream_position_saver` continues to
    remember this position and will restore the position again at
    destruction.

<!-- end list -->

  - `void reset(IStream* newStream)`  
    Restores the saved position of the stream and captures the position
    of `newStream` for future restoration. Throws if the position cannot
    be restored or if the position of the new stream cannot be obtained.
    (There is a bug in the current implementation: If the position of
    the new stream cannot be obtained, we will incorrectly set its
    position to the position captured from the original stream.) The
    `newStream` may not be `nullptr`.

<!-- end list -->

  - `void dismiss()`  
    Cancels the restoration of the saved stream position and makes the
    `stream_position_saver` empty.

## Site helpers

### wil::unique\_set\_site\_null\_call

`wil::unique_set_site_null_call` is an RAII type that calls
`IObjectWithSite::SetSite(nullptr)` on destruction. it follows the
`unique_com_call` pattern; see
[|`unique_com_call`](https://github.com/Microsoft/wil/wiki/RAII-resource-wrappers#wil::unique_com_call)
for further details.

This is usually not constructed explicitly, but is rather returned by
`com_set_site` so that you can set a site, perform an operation, and
then clear the site.

Explicit
usage:

``` c++
// For demonstration purposes only. This pattern is encapsulated in the com_set_site method,
// which you should use instead of writing out these three lines manually.

auto objectWithSite = someObject.query<IObjectWithSite>();
objectWithSite->SetSite(someSite);
auto cleanup = wil::unique_set_site_null_call(objectWithSite.get());

someObject->Execute();

// when cleanup goes out of scope, it will set the site back to nullptr.
```

### wil::com\_set\_site

The `wil::com_set_site` helper method sets an optional site on an
optional object which optionally implements `IObjectWithSite`. It
returns a `unique_set_site_null_call` which sets the site back to null
upon destruction. This is the typical way of using
`unique_set_site_null_call`.

**Gotcha**: If you forget to save the result of `com_set_site`, then the
site is reset immediately, and it looks like your `com_set_site` didn't
do
anything.

``` c++
unique_set_site_null_call com_set_site(_In_opt_ IUnknown* obj, _In_opt_ IUnknown* site);
```

If `obj` is null, or if it does not implement `IObjectWithSite`, then
nothing happens, and the resulting `unique_set_site_null_call` is empty.

If `obj` implements `IObjectWithSite`, then its site is set to `site`,
and the resulting `unique_set_site_null_call` sets `obj`'s site back to
null upon destruction.

Example usage:

``` c++
auto obj = ...;
auto cleanup = wil::com_set_site(obj.get(), site.get());

someObject->Execute();

// when cleanup goes out of scope, it will set the site back to nullptr.
```

If you want to set the site and are not interested in restoring it
afterward, then use

``` c++
auto obj = ...;
wil::com_set_site(obj.get(), site.get()).release();
```

### wil::for\_each\_site

The `for_each_site` function invokes its callback once for each site in
the site chain. All errors are ignored and cause the site chain walk to
terminate. it is typically used for debugging.

``` c++
template<typename TLambda>
void for_each_site(_In_opt_ IUnknown* obj, TLambda&& callback);
```

Example usage:

``` c++
void OutputDebugSiteChainWatchWindowText(IUnknown* site)
{
    OutputDebugStringW(L"Copy and paste these entries into the Visual Studio Watch Window\n");
    wil::for_each_site(site, [](IUnknown* site)
    {
        wchar_t msg[64];
        StringCchPrintfW(msg, ARRAYSIZE(msg), L"((IUnknown*)0x%p)->__vfptr[0]\n", site);
        OutputDebugStringW(msg);
    });
}
```

## Internals

The implementation of the `query` and `copy` method families relies upon
a "query policy" object. The query policy must support the following two
methods:

  - `static HRESULT query(T* ptr, REFIID riid, void** result)`
  - `static HRESULT query(T* ptr, TResult** result)`

These methods convert one type of pointer to another. The `ptr` will not
be null.

In the first overload, the target interface is specified at runtime by
its interface ID. In the second overload, the target interface is
specified at compile time as a function template argument.
Implementations may take advantage of for optimization purposes. For
example, the `default_query_policy` inspects whether the provided
pointer is convertible to the result. If so, then it avoids the
`QueryInterface` call and performs an `AddRef` instead.

There are three query policies currently implemented:

  - `wil::details::agile_query_policy` for `IAgileReference`.
  - `wil::details::weak_query_policy` for `IWeakReference`.
  - `wil::details::default_query_policy` for all other COM interfaces.

The `com_ptr_t` uses these types via specialization of the
`wil::details::query_policy_helper` class template for the specified
interface. It cannot be manually specified (e.g. via a template argument
to the `com_ptr_t` type).

Additionally, the various query and copy methods use these tag values to
force selection of particular
constructors:

| Tag                               | Purpose                   | What happens                                                                         |
| --------------------------------- | ------------------------- | ------------------------------------------------------------------------------------ |
| `wil::details::tag_com_query`     | Construct for `query`     | Throw or fail-fast if the query fails. (Not used by return-code policy.)             |
| `wil::details::tag_try_com_query` | Construct for `try_query` | Construct empty wrapper if the query fails.                                          |
| `wil::details::tag_com_copy`      | Construct for `copy`      | Throw or fail-fast if the copy fails. Construct empty wrapper if the source is null. |
| `wil::details::tag_try_com_copy`  | Construct for `try_copy`  | Construct empty wrapper if the copy fails or the source is null.                     |
|                                   |                           |                                                                                      |
