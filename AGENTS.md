# Code review notes

- For symbol link changes, test ambiguous names and their disambiguated paths, including across modules when external resolution changes. See the [path hierarchy tests](Tests/SwiftDocCTests/Infrastructure/PathHierarchyTests.swift) and [external resolver tests](Tests/SwiftDocCTests/Infrastructure/ExternalPathHierarchyResolverTests.swift).
- For conversion changes, check the affected archive output and diagnostics together. See the [convert action tests](Tests/DocCCommandLineTests/ConvertActionTests.swift).
