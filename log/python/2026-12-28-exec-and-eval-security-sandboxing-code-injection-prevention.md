---
date: 2026-12-28
phase: python
topic: exec and eval security: sandboxing, code injection prevention
---

# exec and eval security: sandboxing, code injection prevention

*Python for data engineering*

## Concept

`exec()` and `eval()` dynamically execute Python code from strings, which is powerful for metaprogramming but introduces severe security risks when strings come from untrusted sources—user input, config files, or external APIs. A malicious string can read files, modify databases, or spawn processes. In data pipelines, this matters most when building dynamic SQL generators, filter expressions, or column transformers from user parameters without validation.

Sandboxing restricts what code can access (filesystem, network, builtins), but Python's sandbox is incomplete and leaks are common. The safer approach: **never use `exec`/`eval` on untrusted input**. Instead, use allowlists (safe function registries), AST parsing to inspect code before running it, or domain-specific languages (DSLs) that parse safely. For pipelines, prefer structured config (YAML/JSON) + explicit mapping over dynamic code execution.

## Practice

**Problem:** You need to let analysts specify dynamic salary filters for a job postings fact table via a configuration string like `"salary_year_avg > 100000 AND job_work_from_home = true"`. Using `eval()` directly is risky; instead, build a safe evaluator with an allowlist.

```python
import ast
import operator

# Safe operator mapping (allowlisted)
SAFE_OPS = {
    ast.Gt: operator.gt,
    ast.Lt: operator.lt,
    ast.GtE: operator.ge,
    ast.LtE: operator.le,
    ast.Eq: operator.eq,
    ast.NotEq: operator.ne,
    ast.And: lambda a, b: a and b,
    ast.Or: lambda a, b: a or b,
}

# Allowlisted columns
ALLOWED_COLUMNS = {'salary_year_avg', 'job_work_from_home', 'job_posted_date'}

def safe_eval_filter(filter_str: str, row: dict) -> bool:
    """Evaluate a filter expression safely without exec/eval."""
    try:
        tree = ast.parse(filter_str, mode='eval')
    except SyntaxError:
        raise ValueError(f"Invalid filter syntax: {filter_str}")
    
    def visit(node):
        if isinstance(node, ast.Compare):
            left = visit(node.left)
            for op, comparator in zip(node.ops, node.comparators):
                right = visit(comparator)
                if type(op) not in SAFE_OPS:
                    raise ValueError(f"Operator {type(op).__name__} not allowed")
                left = SAFE_OPS[type(op)](left, right)
            return left
        elif isinstance(node, ast.Name):
            if node.id not in ALLOWED_COLUMNS:
                raise ValueError(f"Column {node.id} not allowed")
            return row.get(node.id)
        elif isinstance(node, ast.Constant):
            return node.value
        elif isinstance(node, ast.BoolOp):
            op = SAFE_OPS[type(node.op)]
            return op(visit(node.values[0]), visit(node.values[1]))
        else:
            raise ValueError(f"Expression type {type(node).__name__} not allowed")
    
    return visit(tree.body)

# Usage
row = {'salary_year_avg': 120000, 'job_work_from_home': True, 'job_posted_date': '2024-01-15'}
print(safe_eval_filter("salary_year_avg > 100000 AND job_work_from_home = True", row))  # True
```

## Notes

- **Never trust user input to `exec`/`eval`**, even if validated elsewhere—validate at the execution point. A single code path without validation is enough to cause breach.
- **AST parsing** (`ast.parse()`) lets you inspect code structure before running it; combine with allowlists for operators, names, and types to build safe evaluators.
- **Config-first design**: Store filtering/transformation logic as structured data (YAML, JSON, or domain objects), then map to safe functions—this scales better than string evaluation.
- **Related: type hints and schema validation** prevent malformed data from reaching execution; a typed pipeline with validation at ingress edges reduces attack surface for injection.
- **Revisit:** Pickle deserialization, SQL injection prevention (parameterized queries), and secrets management—all follow the same principle: separate code/intent from data, never mix the two.
