# SYS_ident

Identifies a capability type.

## Inputs

| Register | Type  | Purpose              |
|----------|-------|----------------------|
| a1       | caddr | Capability address   |

## Outputs

| Register | Type  | Purpose              |
|----------|-------|----------------------|
| r1       | ctype | Capability type      |

## Errors

* **EINVALCADDR**: Capability address is invalid
