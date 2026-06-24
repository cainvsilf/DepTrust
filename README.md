# DepTrust

DepTrust is a fast dependency vulnerability scanner written in Go. It analyzes project dependencies and identifies known security vulnerabilities (CVEs) in npm (Node.js) and Maven (Java) projects using OSV data.

Developed by cainvsilf

## Features

* Automatic detection of `package.json` and `pom.xml`
* Vulnerability scanning using OSV data
* CVSS v3.1 severity assessment
* Package metadata analysis
* Severity classification: Critical, High, Medium, Low, and Safe
* Remediation recommendations for vulnerable dependencies
* Fast standalone Windows executable
* No additional runtime required

## Download

Download the latest version from the Releases page.

## Usage

Scan the current directory:

```bash
deptrust.exe
```

Scan a specific project:

```bash
deptrust.exe path/to/project
```

Example:

```bash
deptrust.exe my-node-project
deptrust.exe my-java-project
```

## Supported Projects

### npm

```text
package.json
```

### Maven

```text
pom.xml
```

## How It Works

1. Detects supported dependency configuration files.
2. Extracts dependency information.
3. Retrieves vulnerability information from OSV.
4. Calculates severity using CVSS v3.1 metrics.
5. Generates a detailed security report.
6. Provides remediation recommendations.

## Data Sources

* OSV (Open Source Vulnerabilities)
* npm Registry
* Maven Central
* FIRST CVSS v3.1 Specification

## Distribution

DepTrust is distributed as a standalone Windows executable.

No installation or additional runtime is required.

## License

Free for personal, educational, academic, and research use.

Commercial use requires prior written permission.

See the LICENSE file for details.
