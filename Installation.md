### Manual

Drag the Sources folder into your project. [Download](https://github.com/keshavvishwkarma/KVConstraintKit)

### Carthae

github "keshavvishwkarma/KVConstraintKit"

### Cocoaods

pod "KVConstraintKit"

### Swift Package Manager

#### Step 1
File > New > Project

####  Step 2
Create a Package.swift in the root directory.

``` swift
import PackageDescription

let package = Package(
    name: "Name_Of_Your_Package",
    dependencies: [
        .Package(url: "https://github.com/keshavvishwkarma/KVConstraintKit")
     ]
)
```

Run $ swift package fetch
