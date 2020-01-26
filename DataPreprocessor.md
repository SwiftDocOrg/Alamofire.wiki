# DataPreprocessor

Type used to preprocess `Data` before it handled by a serializer.

``` swift
public protocol DataPreprocessor
```

## Conforming Types

\[\`GoogleXSSIPreprocessor\`\](GoogleXSSIPreprocessor), \[\`PassthroughPreprocessor\`\](PassthroughPreprocessor)

## Required Methods

## preprocess(\_:)

Process           `Data` before it's handled by a serializer.

``` swift
func preprocess(_ data: Data) throws  -> Data
```

  - Parameter data: The raw `Data` to process.
