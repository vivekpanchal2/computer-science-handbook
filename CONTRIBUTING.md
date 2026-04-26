# Contributing to Engineering Notes

Thank you for helping improve this knowledge base. This guide explains how to contribute and the standard every document is held to. The bar is simple: **a reader should be able to trust what they read here.**

## Contents

- [Ways to Contribute](#ways-to-contribute)
- [Contribution Workflow](#contribution-workflow)
- [Naming Conventions](#naming-conventions)
- [Documentation Standard](#documentation-standard)
- [Writing Style](#writing-style)
- [Diagrams](#diagrams)
- [Code Examples and Terminal Commands](#code-examples-and-terminal-commands)
- [References](#references)
- [Linking Between Documents](#linking-between-documents)
- [Commit Convention](#commit-convention)
- [Pull Request Checklist](#pull-request-checklist)

## Ways to Contribute

### Add a new technical topic

1. Check the category `README.md` to see whether the topic is already planned, and search open issues and pull requests to avoid duplicate work.
2. If the topic is not listed, open an issue proposing it. Say which category it belongs to and why it deserves its own document.
3. Create the document in the right directory using the [document template](#document-template).
4. Add it to the category `README.md`, and to the learning roadmap if the category has one. Change its status from "Planned" to "Available".
5. Find documents that mention the topic as planned and turn those mentions into links.

### Improve an existing explanation

Clearer wording, a better example, or a missing "why" are all valuable. Keep the document's structure intact, and explain what was unclear before in the pull request description.

### Fix a technical inaccuracy

Accuracy fixes are the most important contributions. Please:

- Describe what is wrong and what is correct.
- Include a **primary source** for the correction, such as an RFC, a specification, or official documentation.
- If behavior differs between implementations (for example, Linux and Windows), document both rather than replacing one with the other.

### Add diagrams and examples

A diagram should explain a process, structure, or flow that is hard to follow in prose. Follow the [diagram guidelines](#diagrams). Examples should use realistic values and the [reserved example values](#use-reserved-example-values).

### Add external references

Add references that a reader can use to verify or go deeper. Follow the [reference guidelines](#references).

## Contribution Workflow

1. **Fork** the repository and clone your fork.
2. **Create a branch** named after the change:

   ```bash
   git checkout -b docs/networking-what-is-a-port
   ```

3. **Write or edit** the document, following this guide.
4. **Preview** the rendered Markdown and Mermaid diagrams, either on GitHub in your fork or in an editor with Mermaid support.
5. **Check links**: every relative link must point to an existing file and heading.
6. **Commit** using the [commit convention](#commit-convention).
7. **Open a pull request** that explains what changed and why, with sources for any factual corrections.

Keep each pull request focused on one topic or one kind of change. Small pull requests are reviewed faster.

## Naming Conventions

### Files and directories

- Use **lowercase kebab-case**: lowercase words separated by hyphens.
- Name a document after the concept or question it answers.
- Use the `.md` extension.
- Every category and subcategory directory is lowercase kebab-case too.

| Good | Avoid |
| --- | --- |
| `what-is-an-ip-address.md` | `What_Is_An_IP_Address.md` |
| `tcp-vs-udp.md` | `TCPvsUDP.md` |
| `database-indexing.md` | `indexes.md` (too vague) |
| `connection-pooling.md` | `connection pooling.md` (spaces) |

Patterns that work well:

- `what-is-<concept>.md` for foundational definitions: `what-is-a-port.md`
- `<a>-vs-<b>.md` for comparisons: `ipv4-vs-ipv6.md`
- `<concept>.md` for mechanisms and techniques: `subnetting.md`, `dns.md`

### Headings

- Exactly **one H1** (`#`) per document: the document title, in title case.
- Use `##` for main sections and `###` for subsections. Do not skip levels.
- Make headings specific. "Why Do IP Addresses Exist?" says more than "Why?".
- Avoid punctuation other than `?` and `-` in headings, so heading anchors stay predictable.

## Documentation Standard

Every technical concept has its own Markdown file. Use the template below as the default structure, and **adapt it to the topic**: a simple concept can merge or skip sections, and a complex one can split a section into several. Never add a section just to fill the template.

| # | Section | Purpose |
| --- | --- | --- |
| 1 | Title and definition | One or two sentences that precisely define the concept |
| 2 | Introduction | Context: where the reader meets this concept and why it matters |
| 3 | Why does this concept exist? | The underlying need or historical constraint |
| 4 | Problems it solves | Concrete problems, ideally with "without it..." contrasts |
| 5 | How it works internally | The mechanism, step by step, from fundamentals to details |
| 6 | Types and classifications | Variants and how they differ |
| 7 | Architecture or working diagram | Mermaid diagrams of the actual process |
| 8 | Practical real-world examples | Where and how it appears in real systems |
| 9 | Code examples or terminal commands | Runnable examples with expected output |
| 10 | Important terminology | Definitions of the key terms |
| 11 | Common misconceptions | What people commonly get wrong, and the correction |
| 12 | Advantages and limitations | Trade-offs, where applicable |
| 13 | Key takeaways | A short summary of what to remember |
| 14 | Related concepts | Relative links to related documents |
| 15 | References and further reading | Verifiable, trustworthy sources |

Diagrams can live inside the sections they explain rather than in a separate section.

### Document template

Copy this skeleton when starting a new document:

````markdown
# Concept Title

[Engineering Notes](../../README.md) › [Category](../README.md) › Subcategory

> **Definition:** One or two precise sentences defining the concept.

## Contents

- [Introduction](#introduction)
- ...

## Introduction

## Why Does This Concept Exist?

## Problems It Solves

## How It Works

## Types and Classifications

## Real-World Examples

## Commands and Code Examples

## Important Terminology

| Term | Meaning |
| --- | --- |
| | |

## Common Misconceptions

## Advantages and Limitations

## Key Takeaways

## Related Concepts

## References and Further Reading

---

**Previous:** [Previous Topic](previous-topic.md) · **Next:** [Next Topic](next-topic.md)
````

Adjust the breadcrumb's relative paths to match the document's depth.

## Writing Style

- **Write for a capable reader who is new to the topic.** Do not assume prior knowledge of the concept itself, but do not explain what a computer is.
- **Define terms on first use.** For example: "a *subnet mask* (a 32-bit value that marks which bits of an address identify the network)".
- **Explain why.** After describing a mechanism, say why it is designed that way.
- **Prefer short sentences and concrete examples** over abstract descriptions.
- **No filler.** Avoid empty openers ("In today's fast-paced world...") and repeated summaries. Every paragraph should teach something.
- **Do not repeat other documents.** Summarize in one or two sentences and link to the document that covers the topic in depth.
- **Use American English** and a neutral, direct tone.

### Separate facts, examples, and implementation details

Readers need to know whether a statement is universally true, an illustration, or specific to one system. Use these conventions:

- **Standardized behavior** is stated plainly and, where possible, cited (for example, "defined in RFC 791").
- **Examples** are introduced as examples ("For example, a home network might use...").
- **Implementation-specific behavior** goes in a GitHub alert block:

  ```markdown
  > [!NOTE]
  > **Implementation-specific:** Linux answers on every address in 127.0.0.0/8 by default; other systems may only configure 127.0.0.1.
  ```

Use other alert types sparingly:

- `> [!TIP]` for practical advice
- `> [!IMPORTANT]` for a point the reader must not miss
- `> [!WARNING]` for a common mistake with real consequences

## Diagrams

Diagrams are written in [Mermaid](https://mermaid.js.org/) inside fenced code blocks, so GitHub renders them and anyone can edit them as text.

````markdown
```mermaid
flowchart LR
    A["Client"] --> B["Router"]
    B --> C["Server"]
```
````

Guidelines:

- **Diagram a process or structure, not a list.** If a bulleted list says the same thing, use the list.
- **Choose the right diagram type:** `flowchart` for architecture and decisions, `sequenceDiagram` for message exchanges over time, `stateDiagram-v2` for state machines.
- **Quote node labels** that contain spaces, punctuation, slashes, or parentheses: `A["Router (192.168.1.1)"]`.
- **Avoid semicolons and `#`** inside labels. They are parsed as syntax.
- **Use `<br/>`** for line breaks inside a label.
- **Keep diagrams small.** Around 5 to 15 nodes is usually right. Split anything larger.
- **Explain the diagram in text** right before or after it. A diagram supports the explanation; it does not replace it.
- **Check that it renders** on GitHub or in the [Mermaid Live Editor](https://mermaid.live/) before submitting.

Do not commit images of diagrams that could be written in Mermaid. If an image is unavoidable, place it in an `images/` directory next to the document, use kebab-case file names, and include alt text.

## Code Examples and Terminal Commands

- **Always specify the language** of a fenced code block: `bash`, `powershell`, `python`, `text`, and so on.
- **Show the prompt and the output separately** so readers know what to type:

  ```console
  $ ip route
  default via 192.168.1.1 dev wlan0 proto dhcp src 192.168.1.42 metric 600
  ```

  Use the `console` language for commands with output, and `bash` for commands without output.
- **Say which operating system** a command is for when it is not portable (Linux, macOS, Windows).
- **Mark abridged or illustrative output.** Real output varies between systems and versions. Say so when the output has been shortened or the values are examples.
- **Test your commands and code** before submitting. Code examples should run as written.
- **Never include secrets**, real credentials, or personal data.

### Use reserved example values

Use values reserved for documentation so examples never point at real systems:

| Kind | Use | Reserved by |
| --- | --- | --- |
| Public IPv4 addresses | `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` | [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737) |
| Public IPv6 addresses | `2001:db8::/32` | [RFC 3849](https://www.rfc-editor.org/rfc/rfc3849) |
| Private IPv4 addresses | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918) |
| Domain names | `example.com`, `example.net`, `example.org` | [RFC 2606](https://www.rfc-editor.org/rfc/rfc2606) |

Well-known real services, such as the public DNS resolver `8.8.8.8`, may be used when the example is specifically about that service.

## References

Good references let a reader verify a claim or learn more.

**Preferred sources, in order:**

1. Standards and specifications: IETF RFCs, IEEE standards, W3C and WHATWG specifications, ISO standards
2. Official documentation: language, OS, database, and cloud provider documentation
3. Registries: IANA and Regional Internet Registry documentation
4. Established textbooks, cited with author, title, edition, and publisher
5. Reputable engineering blogs and educational resources from organizations with recognized expertise

**Rules:**

- **Every reference must be real and must say what you cite it for.** Open each link before adding it. Never cite a source you have not read.
- **Link RFCs through the RFC Editor**, `https://www.rfc-editor.org/rfc/rfcNNNN`, and cite the current RFC, not an obsoleted one, unless the history matters.
- **Describe each reference** in a few words so readers know why to open it.
- **Avoid** unsourced blog posts, content farms, and AI-generated summaries.

## Linking Between Documents

- **Use relative links** for documents in this repository, such as `[What Is an IP Address?](../fundamentals/what-is-an-ip-address.md)`. Do not use absolute GitHub URLs; they break in forks and local clones.
- **Link to a section** with its heading anchor, such as `what-is-an-ip-address.md#how-it-works`. GitHub anchors are the heading in lowercase, with punctuation removed and spaces replaced by hyphens.
- **Do not link to documents that do not exist yet.** Mention planned topics in plain text, for example "subnetting (planned)", and turn them into links when the document is added.
- **Link to the category README** when referring to a whole category.

## Commit Convention

This repository uses [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```text
<type>(<scope>): <short summary in the imperative mood>
```

**Types:**

| Type | Use for |
| --- | --- |
| `docs` | Adding or changing documentation content (most commits) |
| `fix` | Correcting a technical inaccuracy or a broken link |
| `style` | Formatting-only changes that do not change meaning |
| `chore` | Repository maintenance, such as `.gitignore` or tooling configuration |

**Scopes** are category directory names: `networking`, `backend`, `databases`, `system-design`, `software-architecture`, `devops`, `security`, `programming-concepts`. Use `repo` for repository-wide changes.

**Examples:**

```text
docs(networking): add computer network fundamentals
docs(networking): explain IP addressing
docs(backend): document authentication
docs(databases): explain database indexing
docs(system-design): add caching strategies
fix(networking): correct private IPv4 range for 172.16.0.0/12
chore(repo): ignore editor swap files
```

Keep the summary under about 72 characters. Use the commit body to explain *why* when it is not obvious.

**History is never rewritten for appearance.** Do not backdate commits or create artificial history; the log should reflect the actual work.

## Pull Request Checklist

Before opening a pull request, confirm that:

- [ ] The file name is lowercase kebab-case and the file is in the right directory.
- [ ] The document has one H1, a breadcrumb, and a definition.
- [ ] Technical claims are accurate, and corrections include a source.
- [ ] Implementation-specific behavior is labeled.
- [ ] Terms are defined on first use.
- [ ] Mermaid diagrams render correctly on GitHub.
- [ ] Commands and code were tested, and output is marked if abridged.
- [ ] Example addresses and domains use reserved documentation values.
- [ ] All relative links and heading anchors work.
- [ ] References are real, relevant, and described.
- [ ] The category `README.md` (and roadmap, if any) is updated.
- [ ] Commit messages follow the commit convention.

Optional: you can check Markdown formatting with [markdownlint](https://github.com/DavidAnson/markdownlint-cli2) without adding it to the repository:

```bash
npx markdownlint-cli2 "**/*.md"
```

By contributing, you agree that your contributions are licensed under the repository's [CC BY 4.0 license](LICENSE).
