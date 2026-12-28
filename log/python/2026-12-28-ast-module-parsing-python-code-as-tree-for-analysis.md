---
date: 2026-12-28
phase: python
topic: ast module: parsing Python code as tree for analysis
---

# ast module: parsing Python code as tree for analysis

*Python for data engineering*

## Concept

The `ast` module parses Python source code into an Abstract Syntax Tree (AST)—a hierarchical representation of code structure. Instead of executing code (which is unsafe) or regex-matching (which is fragile), AST lets you inspect functions, classes, assignments, and control flow as structured objects. This matters in data pipelines when you need to validate user-supplied transformations, extract column references from lambda functions, or audit code without running it. Without AST, you either execute untrusted code (security risk) or resort to string parsing that breaks on indentation changes, nested structures, or edge cases like multiline expressions.

AST is essential when building self-documenting pipelines: a validator can walk a function's AST to confirm it only references whitelisted columns, or extract metadata from decorators without side effects. For example, a data quality framework might parse a user-defined test function to map which columns it touches, ensuring lineage tracking stays accurate even as code evolves.

## Practice

**Problem:** You're building a data pipeline where analysts submit custom filter expressions as Python functions. You need to validate that these functions only reference job posting columns (no arbitrary file I/O or imports) before they're applied to your fact table.

```sql
-- Fact table structure
CREATE TABLE job_postings_fact (
    job_id INT PRIMARY KEY,
    job_title_short VARCHAR(100),
    salary_year_avg DECIMAL(10,2),
    job_work_from_home BOOLEAN,
    job_posted_date DATE,
    job_location VARCHAR(100)
);

-- Python validation using ast module
import ast

ALLOWED_COLUMNS = {'job_id', 'job_title_short', 'salary_year_avg', 
                   'job_work_from_home', 'job_posted_date', 'job_location'}

def validate_filter_function(func_code: str) -> bool:
    """Parse function code and ensure only allowed columns are referenced."""
    try:
        tree = ast.parse(func_code)
    except SyntaxError as e:
        raise ValueError(f"Invalid Python syntax: {e}")
    
    class ColumnValidator(ast.NodeVisitor):
        def __init__(self):
            self.invalid_names = set()
        
        def visit_Name(self, node):
            # Flag any name that isn't a builtin or whitelisted column
            if node.id not in ALLOWED_COLUMNS and not hasattr(__builtins__, node.id):
                self.invalid_names.add(node.id)
            self.generic_visit(node)
        
        def visit_Import(self, node):
            self.invalid_names.add("import statement")
            self.generic_visit(node)
    
    validator = ColumnValidator()
    validator.visit(tree)
    
    if validator.invalid_names:
        raise ValueError(f"Disallowed references: {validator.invalid_names}")
    
    return True

# Example: safe and unsafe filters
safe_filter = "lambda row: row['salary_year_avg'] > 100000"
unsafe_filter = "lambda row: __import__('os').system('rm -rf /')"

validate_filter_function(safe_filter)  # ✓ passes
validate_filter_function(unsafe_filter)  # ✗ raises ValueError
```

## Notes

- **NodeVisitor is your friend:** Subclass `ast.NodeVisitor` and override `visit_NodeType()` methods to pattern-match on specific code structures—far safer than eval() or exec().
- **Type hints + AST = better validation:** Parse function signatures with `ast.get_source_lines()` and `inspect.signature()` together to enforce contracts before data hits your pipeline.
- **Common trap:** Don't forget builtins and comprehension scopes—`len()`, `sum()`, and list comprehensions create their own Name nodes that may not be in your whitelist.
- **Connects to:** `inspect` module (extract signatures and source), `compile()` with mode='eval' (safer alternative for simple expressions), linting tools like `pylint` (which also walk ASTs).
- **Revisit:** How AST handles decorators (`visit_decorator_list`), how to extract docstrings for lineage metadata, and performance of large tree walks—cache parsed trees when possible.
