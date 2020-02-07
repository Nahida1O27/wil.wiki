The [[WIL|Home]] error observation helpers allow you to observe the errors reported by the WIL [[Error handling helpers]] such as `RETURN_IF_FAILED`, `THROW_IF_FAILED`, and `LOG_IF_FAILED`.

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
