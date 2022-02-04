# Registry Helpers

## Registry watcher
These functions enable observing changes to registry keys

```cpp
auto watcher = wil::make_registry_watcher(HKEY_CURRENT_USER, LR"(Software\Microsoft\Settings)", true, [](wil::RegistryChangeKind changeType)
{
    InvalidateRegistryCache()
});
```