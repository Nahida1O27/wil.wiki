The ad-hoc range helpers assist in creating [range-based `for` loops](http://en.cppreference.com/w/cpp/language/range-for).

## Usage

The ad-hoc range helpers are defined in `wil/common.h`.

```cpp
#include <wil/common.h>
```

## wil::make\_range

```cpp
template<typename T> auto make_range(T begin, T end);        // (1)
template<typename T> auto make_range(T begin, size_t count); // (2)
```

The `make_range` function returns a helper object (of unspecified type) which supports the `begin()` and `end()` methods, so that it can be used by a [range-based `for` loop](http://en.cppreference.com/w/cpp/language/range-for).

  - `T`  
    A random access iterator (such as a pointer).

Version (1) iterates over the range [`begin`, `end`). It must be possible to reach `end` by incrementing `begin` zero or more times.

Version (2) iterates over the range [`begin`, `begin + count`).

### Examples

```cpp
std::vector<int> data = { 1, 1, 2, 3, 3, 4, 5, 5, 6 };
 
auto lower = std::lower_bound(data.begin(), data.end(), 2);
auto upper = std::upper_bound(data.begin(), data.end(), 4);

// prints 2 3 3 4
for (auto& value : wil::make_range(lower, upper))
{
    std::cout << value << " ";
}

// prints 2 3 3
for (auto& value : wil::make_range(lower, 3))
{
    std::cout << value << " ";
}
```




