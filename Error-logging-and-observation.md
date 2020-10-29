The [[WIL|Home]] error logging and observation helpers allow you to observe the errors reported by the WIL [[Error handling helpers]] such as `RETURN_IF_FAILED`, `THROW_IF_FAILED`, and `LOG_IF_FAILED`, either right when the errors are reported (for logging) or after the fact.

## How errors are logged and handled by default

By default, WIL will log failures using [`OutputDebugString`](https://docs.microsoft.com/en-us/windows/win32/api/debugapi/nf-debugapi-outputdebugstringw) if a user-mode debugger is attached to the application process, but do nothing with them otherwise.

So if you have a program like this:

```cpp
#include <exception>
#include "wil/result.h"

void BlowUp() try
{
    throw std::exception{ "Too bad!" };
} CATCH_LOG()

int main()
{
    LOG_HR(E_UNEXPECTED);
    BlowUp();
}
```

then when you run it under a debugger you will see WIL log messages like these:

```
X:\scratch.cpp(12)\scratch.exe!00073551: (caller: 00074A6C) LogHr(1) tid(4ac0) 8000FFFF Catastrophic failure
X:\scratch.cpp(8)\scratch.exe!00073512: (caller: 00073559) LogHr(2) tid(4ac0) 8007023E {Application Error}
The exception %s (0x    Msg:[std::exception: Too bad!] 
```

but when you run it without a debugger, you won't see any output at all.

## Customizing error logging and handling with callbacks

You can add to the default logging behavior by registering callback functions with WIL. Be careful: [don't write code in these callback functions that affects your code's logic](Error-handling-helpers#do-not-depend-on-logging-callbacks-for-awareness-of-errors).

### SetResultLoggingCallback

Use `wil::SetResultLoggingCallback` to set a _process-wide_ callback function
that WIL will call each time it logs a failure. The callback returns void and
takes a single `wil::FailureInfo` parameter that describes the failure being logged.

If you're writing the top-level code of an application, you might place a call to your
preferred logging library in the `SetResultLoggingCallback` callback function.
For this purpose, you can use `wil::GetFailureLogString` to compose a default
log message string. (Note that the `GetFailureLogString` string contains
newlines in the middle and at the end.)

A second call to `SetResultLoggingCallback` will overwrite the callback given
in the previous call.

#### Example

```cpp
// Print every log message to standard error until SetResultLoggingCallback()
// is called with a different callback.
wil::SetResultLoggingCallback([](wil::FailureInfo const &failure) noexcept
{
    constexpr std::size_t sizeOfLogMessageWithNul = 2048;

    wchar_t logMessage[sizeOfLogMessageWithNul];
    wil::GetFailureLogString(logMessage, sizeOfLogMessageWithNul, failure);
    std::fputws(logMessage, stderr);
});
```

### SetResultTelemetryFallback

If your app has a component that uploads reliability metrics, analytics, or telemetry,
consider using `wil::SetResultTelemetryFallback` to set a process-wide callback function
that WIL will call to send its failure messages to this telemetry client.

This callback is syntactically similar to the one taken by `SetResultLoggingCallback`, 
except that the `SetResultTelemetryFallback` one also takes a `alreadyReported` parameter to tell
whether the message has already been sent up to telemetry via a previously registered
`ThreadFailureCallback` (see below).

A second call to `SetResultTelemetryFallback` will overwrite the callback given
in the previous call. However, `SetResultTelemetryFallback` and `SetResultLoggingCallback`
callbacks can coexist.

#### Example

```cpp
wil::SetResultTelemetryFallback([](bool alreadyReportedToTelemetry, wil::FailureInfo const &failure) noexcept
{
    // ...
});
```

### ThreadFailureCallback

Use `wil::ThreadFailureCallback` to add a _thread-local_ callback function
that WIL will call before outputting each error handling helper log message.
You can register as many callbacks as you like with `ThreadFailureCallback`, and they 
_all_ will run;
each call to `ThreadFailureCallback` returns an RAII object that will
automatically unregister the callback when it goes out of scope.

#### Example

```cpp
auto monitor = wil::ThreadFailureCallback([](wil::FailureInfo const &failure) noexcept
{
    bool didReportToTelemetry = false;
    // ...

    // Set didReportToTelemetry to true if we've sent the failure to the telemetry client.
    // If at least one ThreadFailureCallback callback returns true,
    // then a true alreadyReportedToTelemetry flag will be passed to the
    // SetResultTelemetryFallback callback.
    return didReportToTelemetry;
});
```

## ThreadFailureCache

The `ThreadFailureCache` remembers the most recent unique failure that occurred on its thread.

A failure is considered "unique" if has a different error code from the previous error. Errors are commonly propagated up the call stack, resulting in the same error code being reported multiple times. The `ThreadFailureCache` records only the first such error, which is most likely to be the point of origination.

The `ThreadFailureCache` is movable but not copyable. See details below for move semantics.

**Warning**: The `ThreadFailureCache` relies upon its destructor to clean up per-thread state. If the destructor is bypassed (for example, due to a handled structured exception), the per-thread state points to stack structures that no longer exist, and the code will probably crash in mysterious ways.

### Constructors

  - `ThreadFailureCache()`  
     Constructs a `ThreadFailureCache` and begins watching for errors. (See `WatchCurrentThread`.)

  - `ThreadFailureCache(ThreadFailureCache&& other)`  
     Move constructor transfers the cached failure from the other object.

     The new object begins watching for errors **even if the source object was not watching for errors**.

     The source object's error-watching state is **unchanged**. You must stop it manually.

     The source object's error state is invalid. Do not call `GetFailureInfo` on the old object.

### Destructor

  - `~ThreadFailureCache()`  
     If the object was watching for errors, it must be destructed
     from the same thread that called `WatchCurrentThread()`.

### Operators

  - `ThreadFailureCache&& operator=(ThreadFailureCache&& other)`  
    Move assignment operator transfers the cached failure from the other object.

    The error-watching state of the source and destination objects is **unchanged**.

    The source object's failure information is invalid. Do not call `GetFailureInfo` on the source object.

### Methods

  - `IgnoreCurrentThread()`  
    Pause watching for errors from the current thread.
    It is an error to call this method when errors are already being ignored.
    This method must be called from the same thread that called `WatchCurrentThread()`
    most recently.

  - `WatchCurrentThread()`  
    Watch for errors from the current thread,
    which can different from the thread that called
    `IgnoreCurrentThread()`.
    It is an error to call this method when errors are already being watched.

  - `FailureInfo const* GetFailure()`  
    If a failure has been observed, returns a `FailureInfo` pointer
    that describes the most recent unique failure.
    Returns `nullptr` if no failure has been observed.

    The returned `FailureInfo` pointer is valid only until
    the thread next observes an error. Therefore, you should
    call `GetFailure()` only from the thread that is watching,
    or when the object is not watching at all.

### Example

The `ThreadFailureCache` can be used as part of an RAII type
that tracks a sequence of operations leading to a goal.
If the enclosing type did not reach the success state prior to its
destruction (due to early return or exception unwinding),
it can use the `ThreadFailureCache`
to infer a possible reason for the failure.

```cpp
class OperationLogger
{
public:
    OperationLogger() = default;

    ~OperationLogger()
    {
        if (!m_complete)
        {
            auto info = m_cache.GetFailure();
            if (info)
            {
                // log info->hr, info->pszFile, info->uLineNumber, etc.
            }
            else
            {
                // failure not logged by WIL error macro.
                // Could be C++ exception like std::bad_alloc or premature return.
            }            
    }

    void Complete() { m_complete = true; }
private:
    bool m_complete = false;
    ThreadFailureCache m_cache;
};
```

## Remarks

Leak detection tools may report a memory leak in
`wil::details_abi::ProcessLocalStorageData<wil::details_abi::ProcessLocalData>::MakeAndInitialize`.

The first WIL client that uses the error reporting services
allocates this data,
which is then shared with all other WIL clients.
The last WIL client to unload frees the memory.
If the process terminates with active WIL clients,
then the memory is intentionally leaked.
(See [[Shutdown-aware objects]].)

As a result, leak detection tools may generate false positives.

* The module that allocated the memory is not necessarily the one that will free it.
  Leak detection tools may expect modules to free all the memory they allocated,
  unaware that this memory is shared between modules.
* The memory is intentionally leaked if the process shuts down
  while there are still active WIL clients.

See [[Internals Local data]] for implementation details.
