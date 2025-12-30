# SYS_cpu_stat

Returns timing statistics about a given CPU.

## Inputs

| Register | Type  | Purpose              |
|----------|-------|----------------------|
| a1       | u32   | Target CPU ID        |
| a2       | uaddr | cpu\_stat structure  |

The ID of each CPU is noted in the bootinfo structure's cpu\_info list.

### cpu\_stat structure

Each field of the cpu\_stat structure represents the amount of time this CPU has
spent in each state from an arbitrarily defined epoch. Time increases
monotonically at the rate defined by the tick\_rate parameter of the bootinfo
structure.

```hare
// CPU usage statistics.
export type cpu_stat = struct {
	idle: u64,
	user: u64,
	kern: u64,
};
```

## Outputs

The cpu\_stat structure is filled in with the latest timing info.

## Errors

* **ENOENT**: No CPU by this ID was found
* **EFAULT**: The address of the cpu\_stat structure is not valid
