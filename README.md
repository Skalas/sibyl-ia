# Sibyl IA: Super-Excel SQL Agent

**Status:** Prototype / MVP
**Author:** Atlas (Data Engineering Architect) for Miguel Escalante

---

## Executive Summary

Sibyl IA is a lightweight, high-precision "Text-to-SQL Agent" designed for the "Super-Excel" use case. It empowers users to query single, wide tables (CSV/Parquet) using natural language, leveraging DuckDB for speed and SqlGlot for safety.

## Architecture

We use a **Generate-Validate-Execute** pipeline with strict schema injection to minimize hallucinations.

```mermaid
flowchart TD
    User([User Input]) --> Router{Ambiguity Check}
    
    %% Ambiguity Handling
    Router -- "Vague/Unclear" --> Clarifier[Clarification Agent]
    Clarifier --> User
    
    %% Main Path
    Router -- "Clear Intent" --> ContextBuilder[Context Builder]
    
    subgraph Knowledge_Layer
        SchemaStore[(Table Schema)]
        StatsEngine[Stats Engine]
        %% StatsEngine provides distinct values for categorical cols
    end
    
    SchemaStore --> ContextBuilder
    StatsEngine --> ContextBuilder
    
    ContextBuilder --> Generator[SQL Generator LLM]
    Generator --> SQL_Draft[Generated SQL]
    
    subgraph Safety_Layer
        SQL_Draft --> SyntaxCheck[DuckDB Parser / Syntax Validator]
        SyntaxCheck --> ForbiddenCheck{Forbidden Keywords?}
        ForbiddenCheck -- "Yes (DROP/UPDATE)" --> ErrorHandler[Reject & Warn]
        ForbiddenCheck -- "No" --> ColumnValidator{Columns Exist?}
        
        ColumnValidator -- "No" --> RepairAgent[Self-Correction Loop]
        RepairAgent --> Generator
    end
    
    ColumnValidator -- "Yes" --> Executor[Read-Only Executor]
    
    subgraph Execution_Env
        Executor --> DB[(DuckDB / SQL Engine)]
        DB --> Results[Raw Result Set]
    end
    
    Results --> Formatter[Response Formatter]
    Formatter --> User
```

## Core Features

1.  **Single Table Focus:** Optimized for wide tables (Super-Excel), avoiding complex joins initially.
2.  **Schema Injection:** Context includes column names, types, and top 3-5 distinct values for categorical columns (e.g., `Region: ['North', 'South']`) to prevent hallucinations.
3.  **Safety Layer:** Uses `sqlglot` to parse and validate SQL syntax before execution. Strictly read-only (blocks `DROP`, `UPDATE`, `DELETE`).
4.  **Ambiguity Handling:** "Assume High, Verify Low". Defaults to logical assumptions (e.g., "best" = `ORDER BY sales DESC`) but clarifies if entities are unknown.

## Tech Stack

*   **Database:** **DuckDB** (In-process OLAP, reads CSV/Parquet/Pandas natively).
*   **Backend:** Python 3.11+
*   **Validation:** **sqlglot** (SQL Parser/Transpiler).
*   **LLM:** **Claude 3.5 Sonnet** (via Vertex AI) or **GPT-4o**.
*   **Interface:** CLI initially, API via FastAPI planned.

## Project Structure

```text
sibyl-ia/
├── app/
│   ├── core/          # Config, Prompts, Utils
│   ├── engine/        # DuckDB Connection & Executor
│   ├── schema/        # Schema & Stats Extraction Logic
│   ├── safety/        # SqlGlot Validator
│   ├── agent/         # LLM Generation Logic
│   └── main.py        # Entrypoint
├── data/              # Sample CSV/Parquet files
├── docs/              # Architecture & Design Docs
├── tests/
├── Dockerfile
├── pyproject.toml
└── README.md
```

## Quick Start

*(Coming soon)*
