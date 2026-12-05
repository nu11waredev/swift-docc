# Security review notes

See the [upstream security information](https://github.com/swiftlang/swift-docc/security) for swiftlang/swift-docc.

- For HTML output changes, verify that author-provided text and attribute values stay escaped in their respective contexts. Review the [HTML formatter](Sources/DocCHTML/HTMLFormatter.swift) and [HTML output tests](Tests/DocCCommandLineTests/FileWritingHTMLContentConsumerTests.swift).
- For archive rendering changes, verify that documentation paths map to files beneath the selected output directory, including malformed path input. Review the [render node writer](Sources/DocCCommandLine/Action/Actions/Convert/JSONEncodingRenderNodeWriter.swift) and its [tests](Tests/DocCCommandLineTests/JSONEncodingRenderNodeWriterTests.swift).
