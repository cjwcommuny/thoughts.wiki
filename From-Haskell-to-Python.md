## `deriving`

In Haskell we can use the `deriving` keyword to automatically implement `typeclass` (or `interface` in Java), but Python doesn't support this. But luckily, we can use `dataclasses.dataclass` to mimic the `deriving` keyword in some scenarios:

```python
@dataclasses.dataclass(*, init=True, repr=True, eq=True, order=False, unsafe_hash=False, frozen=False, match_args=True, kw_only=False, slots=False)
```

It provides default implementation for `repr`, `eq`, `order` etc.

**(to be continued)**