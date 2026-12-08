# Go Bootcamp — Programming Exercises

A collection of independent Go exercises completed during my software engineering studies at School 21. The repository documents foundational practice rather than a single deployable application.

## Contents

| Module | Topics |
| --- | --- |
| [Day 00](Day00/ex00) | Statistics and numerical processing |
| [Day 01](Day01) | JSON/XML parsing and data comparison |
| [Day 02](Day02) | Filesystem traversal and command-line utilities |
| [Day 04](Day04) | HTTP services, TLS client/server exercises and C interoperability |
| [Day 05](Day05) | Binary trees and algorithmic exercises |
| [Day 06](Day06) | HTTP applications, HTML templates and database-backed content |
| [Day 07](Day07) | Coin-change algorithms, testing and documentation |
| [Day 08](Day08) | Unsafe pointers, reflection and Objective-C interoperability |

## Running an exercise

Clone the repository and enter the individual exercise directory. For example:

```bash
git clone https://github.com/OlgaValieva/golang.git
cd golang/Day00/ex00
go run .
```

Many exercises have their own go.mod file; there is no shared root Go module. Refer to the assignment README and source code for the required input and dependencies. Some later exercises require external services, certificates or macOS-specific tooling.

For a standalone standard-library exercise with tests:

```bash
cd Day07/ex00
go test main.go all_test.go
```

## Status

Historical educational work. Original exercises and assignment documentation are preserved. Builds and tests have not been revalidated across the entire repository. Use isolated local environments and your own disposable credentials and certificates for experiments; do not reuse historical training credentials.
