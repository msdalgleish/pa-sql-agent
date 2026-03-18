# PA SQL Agent

A GitHub Copilot agent that teaches SQL best practices for the Enova cnuapp_prod Snowflake database.

## What It Does

The **SQL Expert Agent** helps you:
- Write efficient, idiomatic SQL queries
- Convert PostgreSQL syntax to Snowflake
- Review queries against company standards
- Understand schema structure and relationships
- Optimize query performance

## Quick Start

### 1. Clone or Download This Repo

```bash
git clone https://github.com/msdalgleish/pa-sql-agent.git
cd pa-sql-agent
```

### 2. Add to Your Project

Copy the `.github/agents/` folder into your SQL query project:

```bash
cp -r .github/agents/ /path/to/your/project/.github/
```

### 3. Use in VS Code

Open your SQL file and:
- Press `Ctrl+Shift+I` (Windows/Linux) or `Cmd+Shift+I` (Mac) to open Copilot
- Type `/SQL` to invoke the agent
- Ask SQL questions naturally

Or the agent auto-activates on any `.sql` file.

## Key Features

### ✅ Enforces Best Practices

- **Schema paths**: Always `CNUAPP_PROD.SCHEMA.TABLE`
- **Functions**: `DIV0()` instead of `nice_div()`, `CURRENT_DATE()` with parentheses
- **Data types**: `::INTEGER` not `::int`
- **Query structure**: JOINs over subqueries, CTEs for clarity

### ✅ Provides Code Review

Built-in checklist for verifying queries meet standards:
- Schema paths correct
- Functions modernized
- Data types normalized
- Query patterns optimized

### ✅ Shows Common Patterns

Real examples of:
- Lookup with fallback values
- Percentage calculations
- Date range filtering
- Window function usage

## Agent Configuration

The agent is defined in `.github/agents/sql-expert.agent.md` with:

```yaml
---
name: sql-expert
description: SQL query expert for Snowflake cnuapp_prod database...
applyTo:
  - "**/*.sql"
  - "SQL Scripts/**"
---
```

It:
- Applies to all `.sql` files and SQL Scripts folders
- Can be invoked manually as `/SQL`
- Uses full Copilot tools (file reading, analysis, suggestions)

## Agent Knowledge

The agent knows about:

**Database**: `cnuapp_prod` on Snowflake account `enova`

**Schemas**:
- `cnu` - Main CNU application data
- `physical_payments_us` - ACH payment data
- `bi_dev` - Reference/lookup data
- `private` - Sensitive data (people, sources)

**Warehouses**:
- `analytics_wh_m` - Interactive queries
- `analytics_wh_l` - Large queries
- `analytics_wh_xl` - Very large queries

## Example Usage

**You**: "Write a query to get monthly lead decline metrics by rejection reason"

**Agent**: Returns a properly structured query with:
- Full schema paths
- Correct Snowflake syntax
- Optimized JOINs over subqueries
- Clear comments explaining logic
- Recommendation for which warehouse to use

## Reference

For full SQL best practices guidance, see the agent file:
- [.github/agents/sql-expert.agent.md](./.github/agents/sql-expert.agent.md)

Includes:
- 11 detailed best practice sections
- Code review checklist
- Common pattern examples
- Performance guidelines

## Sharing

This repo is **public** — feel free to:
- Fork and customize for your company
- Share with your team
- Submit improvements via pull requests
- Reference in your projects

## Notes

- This agent requires **GitHub Copilot** (free with GitHub account)
- Works in VS Code with Copilot extension installed
- Optimized for Snowflake SQL (PostgreSQL syntax supported with conversions)
- Company-specific knowledge for Enova cnuapp_prod database

---

Built with ❤️ for SQL quality at Enova
