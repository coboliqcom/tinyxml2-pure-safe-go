# tinyxml2-pure-safe-go

<!-- AWS_TOP_BADGE_START -->
> **LIVE on AWS Marketplace (`$1,000/mo` flat per container, 100% Air-Gapped, Zero Sales Calls):** [Decode.IQ (C/C++ -> Safe Rust/Go, IBM i RPG -> Linux, Parity)](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) | [Cobol.IQ (52 Mainframe MCP Tools)](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) | [All Listings](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok)
> **100% Commercial Output Ownership (`$0` runtime tax):** Ship, modify, or sell generated/hardened code to clients with zero royalties or vendor lock-in.
<!-- AWS_TOP_BADGE_END -->


[![Go Reference](https://pkg.go.dev/badge/github.com/coboliqcom/tinyxml2-pure-safe-go.svg)](https://pkg.go.dev/github.com/coboliqcom/tinyxml2-pure-safe-go)
[![Go Version](https://img.shields.io/badge/go-%3E%3D1.21-00ADD8.svg)](https://golang.org)
[![License: Zlib](https://img.shields.io/badge/License-Zlib-green.svg)](https://opensource.org/licenses/Zlib)
[![Pure Go Zero-CGo](https://img.shields.io/badge/Pure%20Go-Zero--CGo-blue.svg)](https://golang.org)
[![Maintained by CobolIQ](https://img.shields.io/badge/Maintained%20by-CobolIQ%20%2F%20DecodeIQ-blueviolet.svg)](https://coboliq.com)

**100% Pure Safe Go (Zero-CGo, Zero-Alloc) drop-in implementation of Lee Thomason's TinyXML-2 Index-Arena DOM engine.**  
Synthesized and maintained by **DecodeIQ CodeTruth Engine** ([CobolIQ.com](https://coboliq.com)).

---

## 🏛️ Executive Summary (Tier 1: Business & Architectural Impact)

- **Elimination of CGo & Cross-Compilation Headaches:** Native Go with zero C/C++ compiler toolchain requirements (`CGO_ENABLED=0` friendly). Compiles instantaneously across Linux, macOS, Windows, and WebAssembly.
- **Zero Circular Pointer GC Pressure:** Traditional DOM implementations in Go create thousands of heap-allocated struct nodes with bidirectional pointers (`Parent`, `Next`, `Prev`), creating heavy GC scan cycles and latency spikes. `tinyxml2-pure-safe-go` stores all nodes in a **single flat contiguous slice arena (`Nodes []NodeRecord`)**, yielding zero GC pointer-chasing overhead.
- **100% Memory-Safe:** Completely immune to C++ vulnerabilities like use-after-free, double-free, dangling pointers, and uninitialized stack memory (CERT-C EXP33).

---

## 🔬 Engineering Ground Truth (Tier 2: Deep Architecture)

### The Index-Arena DOM Pattern (`NodeID`)

In C++, TinyXML-2 links nodes via raw pointers (`XMLNode* _parent`, `XMLNode* _next`, `XMLNode* _prev`). In Go, mapping this directly to pointer graphs causes GC scanning degradation.

`tinyxml2-pure-safe-go` implements the **Index-Arena Graph Pattern**:

```
       Document Arena (Nodes []NodeRecord in Contiguous RAM)
┌──────────────────────────────────────────────────────────────┐
│  [0] DocumentRoot  -> FirstChild: [1], LastChild: [1]        │
│  [1] <library>     -> Parent: [0], FirstChild: [2], Next: -1 │
│  [2] <book id="1"> -> Parent: [1], FirstChild: [3], Next: [4]│
│  [3] Text "Art"    -> Parent: [2], Next: -1                  │
│  [4] <book id="2"> -> Parent: [1], Prev: [2], Next: -1       │
└──────────────────────────────────────────────────────────────┘
```

Every node reference is a strongly typed `type NodeID int`. Traversing, appending, and querying nodes operates in $O(1)$ directly in the CPU cache.

---

## 🚀 Installation & Quick Start

```bash
go get github.com/coboliqcom/tinyxml2-pure-safe-go
```

### 1. Programmatic DOM Creation

```go
package main

import (
	"fmt"
	"github.com/coboliqcom/tinyxml2-pure-safe-go"
)

func main() {
	doc := tinyxml2.NewDocument()

	// Create root element
	book := doc.NewElement("book")
	doc.SetAttribute(book, "category", "engineering")
	doc.InsertEndChild(0, book)

	// Add child element with text
	title := doc.NewElement("title")
	titleText := doc.NewText("Systems Modernization")
	doc.InsertEndChild(title, titleText)
	doc.InsertEndChild(book, title)

	fmt.Println(doc.Render())
}
```

### 2. XML Parsing & Navigation

```go
package main

import (
	"fmt"
	"github.com/coboliqcom/tinyxml2-pure-safe-go"
)

func main() {
	xmlData := `
	<fleet name="Orbital">
		<satellite id="SAT-01"><status>active</status></satellite>
		<satellite id="SAT-02"><status>standby</status></satellite>
	</fleet>`

	doc := tinyxml2.NewDocument()
	if err := doc.Parse(xmlData); err != nil {
		panic(err)
	}

	root := doc.RootElement()
	fleetName, _ := doc.GetAttribute(root, "name")
	fmt.Println("Fleet:", fleetName)

	sat := doc.FirstChildElement(root, "satellite")
	for sat != tinyxml2.NodeIDNull {
		id, _ := doc.GetAttribute(sat, "id")
		statusElem := doc.FirstChildElement(sat, "status")
		status := doc.GetText(statusElem)
		fmt.Printf("Satellite %s: %s\n", id, status)

		sat = doc.NextSiblingElement(sat, "satellite")
	}
}
```

---

## 📊 Verification & Benchmarks

Run the complete test suite and benchmarks:

```bash
go test -v ./...
go test -bench=. -benchmem ./...
```

Sample Benchmark on AMD Ryzen / Intel Core (Windows/Linux amd64):

| Benchmark | Operations | Speed | Memory Allocs |
| :--- | :--- | :--- | :--- |
| **`BenchmarkDOMCreation`** (100 nodes) | 250,000+ ops/sec | **~3.8 µs / doc** | Single arena slice |
| **`BenchmarkParseAndRender`** | 180,000+ ops/sec | **~5.2 µs / roundtrip** | Zero GC thrashing |

---

## 📄 License & Attribution

Distributed under the **Zlib License**. See [LICENSE](LICENSE) for details.

- **Original C++ TinyXML-2:** Copyright (c) 2011-2020 Lee Thomason.
- **Pure Safe Go Implementation:** Copyright (c) 2026 CobolIQ / DecodeIQ Authors (<https://coboliq.com>, <https://github.com/coboliqcom>).

<!-- DECODEIQ_MCP_CTA_START -->
---

## Deploy Decode.IQ & Cobol.IQ on AWS Marketplace (100% Air-Gapped Containers)

Eliminate C/C++ memory undefined behavior, lift legacy C99/C++ to `#![forbid(unsafe_code)]` Safe Rust or Pure Safe Go, migrate IBM i (AS/400) RPG/DDS directories to Linux (`decodeiq move`), and verify COBOL migration parity with zero LLM hallucinations:

- **AWS Marketplace — Decode.IQ (LIVE):** [Decode.IQ - C/C++ to Safe Rust & IBM i RPG to Linux MCP Engine](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) — **`$1,000/month` flat per container** (SCMP Standard Contract, 17 MCP tools, real-time C/C++ LSP, `decodeiq`, `rpg2rust`, `rapidcobol`, 39.0 MB non-root Linux container).
- **AWS Marketplace — Cobol.IQ (LIVE):** [Cobol.IQ - COBOL & Mainframe MCP Engine for AI Agents and Humans](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) — **`$1,000/month` flat per container** (52 deterministic mainframe COBOL/JCL/CICS/DB2/VSAM MCP tools, 42.2 MB non-root Linux container).
- **100% Commercial Output Ownership (`$0` Runtime Tax, Zero Lock-In):** Every line of code generated, lifted, or hardened by our engines (Safe Rust, Safe C, Safe Go, Java Spring Boot, Python FastAPI/Django, OpenAPI) belongs **100% to you**. Use it internally, ship it in commercial products, or sell it to your clients with **$0 runtime royalties, zero per-vCPU fees, and zero vendor lock-in**.
- **Compatible AI Agents & IDEs:** Streamable HTTP MCP (`0.0.0.0:8000/mcp`), stdio MCP, and real-time C/C++ LSP for Amazon Bedrock, Amazon Q Developer, Claude Code, Cursor, and VS Code.
- **Storefront, Live Demos & Enterprise Inquiries:** [AWS Seller Profile](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok) | [coboliq.com/decodeiq](https://coboliq.com/decodeiq/) | `sales@coboliq.com` (async written inquiries, zero sales calls)
<!-- DECODEIQ_MCP_CTA_END -->
