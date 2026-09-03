# CodeVista

**CodeVista** is an interactive source-code analysis and visualization tool that helps developers understand unfamiliar codebases without having to manually trace every file and dependency.

Instead of looking at a project as a collection of separate files, CodeVista builds a visual representation of how the codebase is structured, how files depend on each other, how execution flows through the project, and what parts of the system may be affected when a change is made.

## What problem does CodeVista solve?

Understanding an existing codebase can take a lot of time, especially when the project contains many files with dependencies spread across different modules.

A developer might have to:

* Go through the project structure manually
* Find imports and dependencies between files
* Trace how execution moves through the code
* Understand the architecture before making changes
* Figure out which files could be affected by a modification
* Read large amounts of source code just to understand one module

CodeVista brings these tasks together in one interface and provides visual and automated assistance for codebase exploration.

## Key Features

### 📁 Codebase Explorer

Upload a project or provide a repository and explore its complete file structure through an interactive file tree.

### 🔗 Dependency Analysis

CodeVista extracts relationships between files and modules and represents them as an interactive dependency graph.

This makes it easier to identify:

* Direct dependencies
* Dependent files
* Highly connected modules
* Relationships between different parts of the project

### 🏗️ Architecture Visualization

The architecture view provides a higher-level representation of the project, helping users understand how different modules and components are organized.

### 🔄 Execution Flow

The execution-flow view helps trace how the application moves between important files and functions, making it easier to follow the path of execution.

### 📊 Interactive Dependency Graph

The dependency graph allows users to inspect individual nodes and explore their relationships instead of reading the entire codebase at once.

### 🧩 AST-Based Code Analysis

CodeVista uses **Abstract Syntax Tree (AST)** based analysis to extract structural information from source code.

This allows the system to identify code-level relationships rather than relying only on plain-text searches.

### UML Diagram Generation

CodeVista can generate UML-style representations of code structure to provide another way of understanding relationships between classes and components.

### 🔍 Code Viewer

Source files can be opened directly inside the application with syntax highlighting and language-aware presentation.

### 🤖 LLM-Assisted Module Summarisation

For selected modules, CodeVista can use an LLM to generate concise summaries of the code.

The summarisation process works on a bounded subset of relevant files rather than sending an entire large repository to the model. Files can be selected based on their importance/centrality to the module being analysed.

### 💭 What-If Analysis

The What-If view helps explore the potential impact of modifying a particular part of the codebase.

It can be used to reason about which files or dependencies may be affected by a proposed change.

### 📝 Change Planning

CodeVista provides a change-planning interface to help identify the files and areas that may need to be considered before implementing a modification.

### 📦 Multiple Input Methods

The application is designed to work with codebases provided through repository-based input as well as uploaded project archives.

---

## How CodeVista Works

At a high level, the analysis pipeline can be viewed as:

```text
                Codebase
                   │
          ┌────────▼────────┐
          │  Codebase Input │
          │ GitHub / ZIP    │
          └────────┬────────┘
                   │
                   ▼
          ┌─────────────────┐
          │ Project Parsing │
          └────────┬────────┘
                   │
          ┌────────▼────────┐
          │  AST / Import   │
          │    Analysis     │
          └────────┬────────┘
                   │
          ┌────────▼────────┐
          │ Dependency &    │
          │ Structure Model │
          └────────┬────────┘
                   │
       ┌───────────┼────────────┐
       ▼           ▼            ▼
  Dependency   Architecture  Execution
     Graph        View         Flow
       │           │            │
       └───────────┼────────────┘
                   ▼
          ┌─────────────────┐
          │ LLM Assistance  │
          │ & Summarisation │
          └────────┬────────┘
                   │
                   ▼
          Code Understanding
```

The goal is to combine **static code analysis, graph-based visualization and LLM assistance** rather than depending on a single technique.

---

## Tech Stack

### Frontend

* React
* TypeScript
* Vite
* CSS

### Code Analysis

* AST-based parsing
* Dependency extraction
* Import/relationship analysis
* Source-code parsing utilities

### Visualization

* Interactive dependency graphs
* UML diagrams
* Mermaid-based rendering
* Interactive node and file exploration

### State Management

* Zustand

### Code & Repository Handling

* GitHub API / Octokit
* ZIP parsing
* File-tree parsing
* Syntax highlighting

### AI

* LLM-assisted module summarisation
* Ollama integration for local LLM usage

### Testing

* Vitest

### Deployment

* Vercel

---

## Project Structure

```text
CodeVista/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── AnalyzePanel.tsx
│   │   ├── ArchitecturePanel.tsx
│   │   ├── ChangePlannerPanel.tsx
│   │   ├── DependenciesPanel.tsx
│   │   ├── DependencyGraph.tsx
│   │   ├── ExecFlowPanel.tsx
│   │   ├── FileTree.tsx
│   │   ├── FileViewer.tsx
│   │   ├── NodeDetailsPanel.tsx
│   │   ├── UmlDiagram.tsx
│   │   ├── UploadZone.tsx
│   │   └── WhatIfPanel.tsx
│   │
│   ├── hooks/
│   │   └── useGraphState.ts
│   │
│   ├── lib/
│   │   ├── astParser.ts
│   │   ├── dependencyExtractor.ts
│   │   ├── highlighter.ts
│   │   ├── languageMap.ts
│   │   ├── mermaidRenderer.ts
│   │   ├── octokit.ts
│   │   ├── ollama.ts
│   │   ├── treeParser.ts
│   │   └── zipParser.ts
│   │
│   ├── stores/
│   │   ├── analysisStore.ts
│   │   └── fileStore.ts
│   │
│   ├── types/
│   │   └── index.ts
│   │
│   ├── App.tsx
│   └── main.tsx
│
├── tests/
│
├── package.json
├── vite.config.ts
├── tsconfig.json
└── vercel.json
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Kolli-Vaishnavi/CodeVista.git
cd CodeVista
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file based on `.env.example`.

```bash
cp .env.example .env
```

Add the required API keys/configuration values to the `.env` file.

> Do not commit your `.env` file. It is intentionally excluded through `.gitignore`.

### 4. Start the development server

```bash
npm run dev
```

The application will be available through the local Vite development server.

### 5. Run tests

```bash
npm test
```

---

## Example Workflow

A typical CodeVista workflow looks like:

```text
1. Provide a codebase
        ↓
2. Explore the project structure
        ↓
3. Analyze dependencies
        ↓
4. Inspect the dependency graph
        ↓
5. Explore architecture / execution flow
        ↓
6. Select a module or file
        ↓
7. View source and relationships
        ↓
8. Generate an LLM-assisted summary
        ↓
9. Perform What-If / Change Planning analysis
```

---

## Design Approach

CodeVista is built around the idea that **code understanding should be visual and interactive**.

The project combines three main approaches:

### Static Analysis

Structural information is extracted directly from source code using parsing and dependency analysis.

### Graph-Based Representation

Relationships between files and modules are represented as graphs, allowing users to navigate a codebase through connections rather than only through a directory structure.

### LLM Assistance

LLMs are used where semantic understanding is useful, particularly for summarising selected modules and helping users reason about changes.

The LLM is therefore treated as an additional layer of assistance rather than the only source of information about the codebase.

---

## Current Scope

CodeVista currently focuses on helping developers understand and navigate existing codebases.

The main areas covered are:

* Project structure
* File relationships
* Dependencies
* Architecture
* Execution flow
* Source-code inspection
* UML-style representation
* Module summarisation
* Change impact exploration

The analysis is intentionally bounded when working with LLMs so that large repositories can be handled without sending the complete codebase to a model at once.

---

## Future Improvements

Some areas that can be explored further include:

* Support for additional programming languages
* More precise inter-procedural analysis
* Improved execution-flow extraction
* More advanced change-impact analysis
* Larger and more complex repository support
* Better ranking of important/central files
* Improved LLM context selection
* Repository history and Git-diff based analysis
* More detailed architectural pattern detection
* Automated documentation generation

---

## Project Status

🚧 **Active development**

CodeVista is being developed as a project focused on improving how developers understand unfamiliar and complex software systems through a combination of program analysis, visualization and AI-assisted reasoning.

---

## Author

**Kolli Vaishnavi**

GitHub:
https://github.com/Kolli-Vaishnavi
