# Engineering Notes

[![Docs: Markdown](https://img.shields.io/badge/docs-Markdown-000000?logo=markdown&logoColor=white)](#how-to-navigate-this-repository)
[![Diagrams: Mermaid](https://img.shields.io/badge/diagrams-Mermaid-FF3670?logo=mermaid&logoColor=white)](https://mermaid.js.org/)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![Status: Active Development](https://img.shields.io/badge/status-active%20development-brightgreen.svg)](#topic-categories)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-blue.svg)](CONTRIBUTING.md)

An open technical knowledge base for software engineering and computer science: networking, backend development, databases, system design, software architecture, DevOps, security, and programming concepts.

Each concept gets its own focused document that starts from first principles, explains **why** the concept exists and **how** it works internally, and backs its claims with primary sources such as RFCs, specifications, and official documentation.

## Purpose and Objectives

Most engineering knowledge is scattered across specifications, blog posts, and half-remembered conference talks. This repository collects it into one consistent, well-linked reference.

The objectives are to:

- **Explain from fundamentals to internals.** Every document builds up from a precise definition to how the mechanism actually works.
- **Explain the "why", not just the "what".** Understanding the problem a design solves makes the design easy to remember and reason about.
- **Stay technically accurate.** Claims are verifiable, examples are realistic, and implementation-specific behavior is labeled as such.
- **Be practical.** Documents include terminal commands, expected output, and code you can run.
- **Connect ideas.** Related concepts are linked so readers can follow a topic as deep as they need.

## Topic Categories

| Category | What it covers | Status |
| --- | --- | --- |
| [Networking](networking/) | How data moves between machines: addressing, protocols, and network architecture | Complete |
| [Backend](backend/) | Server-side application development: APIs, authentication, concurrency, and caching | Planned |
| [Databases](databases/) | Data storage and retrieval: data models, indexing, transactions, and replication | Planned |
| [System Design](system-design/) | Designing large-scale systems: scalability, availability, and trade-offs | Planned |
| [Software Architecture](software-architecture/) | Structuring software: architectural styles, patterns, and design principles | Planned |
| [DevOps](devops/) | Building, shipping, and running software: CI/CD, containers, and observability | Planned |
| [Security](security/) | Protecting systems and data: cryptography, authentication, and common vulnerabilities | In progress |
| [Programming Concepts](programming-concepts/) | Language-independent foundations: memory, concurrency, type systems, and paradigms | Planned |

**Networking** is the first fully documented category. Start with its [learning roadmap](networking/README.md#learning-roadmap), or go straight to the first document: [What Is a Computer Network?](networking/fundamentals/what-is-a-computer-network.md)

## Documentation Principles

Every document in this repository follows these principles:

1. **One concept per document.** Each file answers one question well, which keeps documents focused and easy to link.
2. **Accuracy over breadth.** A shorter, correct explanation is better than a long, approximate one.
3. **Facts, examples, and implementation details are kept separate.** Standardized behavior is stated as fact; OS-, vendor-, or version-specific behavior is explicitly labeled.
4. **Realistic examples.** Example values are plausible, and IP addresses and domains come from ranges reserved for documentation, so examples never point at someone's real system.
5. **Diagrams that explain processes.** Diagrams are written in [Mermaid](https://mermaid.js.org/) so they render natively on GitHub and can be edited as text, and they are only added when they clarify a mechanism.
6. **Primary sources.** References point to RFCs, standards, official documentation, and well-established textbooks.
7. **Plain, precise English.** Technical terms are defined the first time they appear.

The full standard, including the document template, is in [CONTRIBUTING.md](CONTRIBUTING.md#documentation-standard).

## How to Navigate This Repository

### Repository layout

```text
engineering-notes/
├── README.md                  # You are here
├── CONTRIBUTING.md            # How to contribute, plus the documentation standard
├── LICENSE                    # CC BY 4.0
├── networking/
│   ├── README.md              # Category overview and learning roadmap
│   ├── fundamentals/          # Core concepts: networks, IP and MAC addresses, ports
│   ├── protocols/             # TCP/IP, TCP vs UDP, HTTP/HTTPS, DNS
│   ├── addressing/            # IPv4 vs IPv6, public vs private IPs, subnetting, DHCP
│   └── architecture/          # OSI model, routers and switches, how the internet works
├── backend/
├── databases/
├── system-design/
├── software-architecture/
├── devops/
├── security/
└── programming-concepts/
```

### Finding your way around

- **Each category has a `README.md`** that describes its scope, lists the available documents, and shows the topics planned next.
- **Larger categories are split into subdirectories** by theme (for example, `networking/protocols/`).
- **Each document opens with a breadcrumb** that links back to its category, and **ends with "Related Concepts"** so you can keep exploring.
- **Topics marked "planned"** are on the roadmap but not written yet. Contributions are welcome.

### Reading a document

Most documents follow the same structure, so once you have read one you know where to look in the next:

1. Definition and introduction
2. Why the concept exists and the problems it solves
3. How it works internally, with diagrams
4. Types and classifications
5. Real-world examples, code, and terminal commands
6. Terminology, common misconceptions, and limitations
7. Key takeaways, related concepts, and references

Simple concepts skip sections that do not apply.

> [!TIP]
> GitHub renders Mermaid diagrams automatically. To render them locally, use an editor with Mermaid support, or paste a diagram into the [Mermaid Live Editor](https://mermaid.live/).

## Contributing

Contributions are welcome, including new topics, clearer explanations, corrections, diagrams, and better references. Please read [CONTRIBUTING.md](CONTRIBUTING.md) for the documentation standard, naming conventions, and pull request process.

If you find a technical inaccuracy, please open an issue or submit a pull request with a source that supports the correction.

## License

This work is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE).

You are free to share and adapt the material for any purpose, including commercially, as long as you give appropriate credit, link to the license, and indicate if changes were made.
