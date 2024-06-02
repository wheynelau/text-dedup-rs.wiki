# Learning points between rust and python


## Integer overflow

In Rust, integer overflow is a runtime error.  
In Python, it is mostly abstracted by using arbitrary precision integers.

This works: 
```python
2**64 - 1
```

This doesn't:
```rust
let x: u64 = 2u64.pow(64) - 1;
```

Infact: `2u64.pow(64)` fails, not allowing the subtraction to happen. To get the maximum value of a u64, use `u64::MAX`.

With that out of the way, here were the issues I faced.  
Not knowing how numpy handled integer overflow, I was getting incorrect results in Rust, even thinking I needed u128.

That resulted in a drastic loss in performance because of the need to convert between u64 and u128.

Initially I thought that numpy handled it the same way as python, where it calculates arbitrary precision integers, but that was not the case. 

After investigating, I found that numpy wraps around the integer, which is why I was getting incorrect results in Rust.

Python:
```python

import numpy as np

max_uint64 = np.uint64((1 << 64) - 1)  
overflow_uint64 = max_uint64 + np.uint64(1)

print(f"Max uint64: {max_uint64}")
print(f"Overflow uint64: {int(overflow_uint64)}")

Max uint64: 18446744073709551615
Overflow uint64: 0
RuntimeWarning: overflow encountered in scalar add
  overflow_uint64 = max_uint64 + np.uint64(1)
```

To replicate the same behavior in Rust, the `wrapping_add` method can be used.

Rust:
```rust
fn main() {
    let max_hash:u64 = u64::MAX;
    let overflow:u64 = max_hash.wrapping_add(1u64);
    assert_eq!(0,overflow, "Overflow is not zero");
}
```

## Overhead

I noticed there was a bit of overhead when a return value was called from rust to python. 

Additionally, it is faster than when dealing with a large number of elements. As such, it is better  
to batch process the data in Rust and return the result to Python.

## Mini optimizations

- Allocating Vec from capacity is faster than pushing elements one by one.
- Using of lazy statics for global variables.