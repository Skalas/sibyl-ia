# Super-Excel: Text-to-SQL Agent Architecture

**Status:** Draft / MVP Proposal
**Author:** Atlas (Data Engineering Architect) for Miguel Escalante

---

## 1. Executive Summary

This architecture enables users to query a **single, wide table** ("Super-Excel") using natural language. It prioritizes **safety** (read-only enforcement), **precision** (schema-aware generation), and **speed** (using DuckDB).

The core innovation is a **Generate-Validate-Execute** pipeline that injects statistical metadata (e.g., top 5 values for categorical columns) into the LLM context to reduce hallucinations.

---

## 2. Architecture Diagram (Mermaid)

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

---

## 3. Tech Stack Recommendation

For a "Super-Excel" scenario, **DuckDB** is vastly superior to SQLite or Postgres.

*   **Database Engine:** **DuckDB** (In-process, vectorized, extremely fast for analytics).
*   **Backend:** Python + **Pydantic** (Strict typing).
*   **LLM:** **Claude 3.5 Sonnet** (Best at SQL) or **GPT-4o**.
*   **Validation:** **sqlglot** (Python library to parse and transpile SQL).

---

## 4. Prompt Strategy (System Prompt)

The prompt uses **Schema Injection** + **Data Hints** (top distinct values) to ground the LLM.

```text
You are a high-precision SQL Expert for a data analysis tool.
Your goal is to generate a single, valid DuckDB SQL query to answer the user's question based on the table provided.

### TARGET TABLE SCHEMA
Table Name: `super_dataset`
Columns:
- `transaction_id` (VARCHAR)
- `transaction_date` (DATE)
- `customer_segment` (VARCHAR) - Sample values: ['Consumer', 'Corporate', 'Home Office']
- `region` (VARCHAR) - Sample values: ['North', 'South', 'EMEA', 'APAC']
- `sales_amount` (DOUBLE)
- `discount_rate` (DOUBLE) - Values between 0.0 and 1.0
- `profit` (DOUBLE)

### RULES & CONSTRAINTS
1. **Read-Only:** You must ONLY generate `SELECT` statements. Never use UPDATE, DELETE, DROP, or ALTER.
2. **Dialect:** Use DuckDB SQL syntax (Standard SQL compatible).
3. **Date Handling:** Use `CAST('2023-01-01' AS DATE)` for literals.
4. **Ambiguity:** If the user asks for "best" or "top", default to ordering by `sales_amount DESC` or `profit DESC` unless specified.
5. **Formatting:** Return ONLY the raw SQL query. Do not use Markdown backticks. Do not add explanations.
6. **Limits:** Always add `LIMIT 100` if the query is not an aggregation, to prevent flooding the UI.

### USER QUESTION
{user_question}

### DATA HINTS
(Example: If asking for 'Consumer' segment, use `customer_segment = 'Consumer'`)

### SQL OUTPUT
```

---

## 5. Ambiguity Handling Strategy

**"Assume High, Verify Low"**

1.  **Defaults:** Hardcode common defaults in the prompt (e.g., "best" = `ORDER BY profit DESC`).
2.  **Metadata Check:** If the generated SQL filters by a value that *does not exist* in our stats (e.g., `WHERE region = 'East'` but valid is only `North`), stop and ask.
3.  **Clarification Loop:** Instead of executing, return a structured question: *"I couldn't find 'East'. Did you mean 'EMEA'?"*

---

## 6. Implementation Plan (Prototype)

### Phase 1: The Engine (Days 1-2)
1.  **Setup DuckDB:** Load CSV/Parquet.
2.  **Schema Extractor:** Python function `get_schema_context()` (names + types).
3.  **Stats Extractor:** Python function to get `SELECT DISTINCT` for categorical columns.

### Phase 2: The Agent (Days 3-4)
1.  **Generator:** Implement `generate_sql(question, schema)` with LLM.
2.  **Validator:** Implement `validate_sql(sql)` using `sqlglot` (Safety check).
3.  **Executor:** Implement `run_query(sql)` -> DataFrame.

### Phase 3: The UI & Polish (Day 5)
1.  **Ambiguity Handler:** Add clarification logic.
2.  **Formatter:** Render results as tables or summary cards.
