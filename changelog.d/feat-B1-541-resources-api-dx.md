### Added

- **Generated DTOs for resource templates** (plan 80, B1-541). `BindResourceDto`, `MoveResourceDto`, `ResourceAddressDto` and `ImportResourceDto` are new; `CheckDto` and `CreateAssignmentDto` gain `resource`, and the catalog import DTOs gain `resources`, `on` and `assignableOn`. The SDK has no helpers for item scopes yet: these are the wire shapes only.
