---
date: 2026-12-28
phase: python
topic: dir() filtering for reflection in CLI introspection
---

# dir() filtering for reflection in CLI introspection

*Python for data engineering*

## Concept

`dir()` returns all attributes and methods of an object, including inherited ones and dunders. When building CLI introspection tools—like auto-documenting a data pipeline or generating help text from a class—filtering `dir()` output is essential to surface only relevant, user-facing members. Without filtering, you expose implementation details (private methods, magic methods), which confuses users and bloats generated documentation.

In data engineering contexts, this matters when you're building self-describing pipeline code: a `PipelineTask` class should advertise its `execute()` and `config` attributes, not `__init__`, `__dict__`, or `_internal_cache`. When introspection is unfiltered, your auto-generated CLI help becomes noise.

Filtering is fragile without intent: `[x for x in dir(obj) if not x.startswith('_')]` catches private members but misses abstract methods you *should* document, or leaves in inherited cruft. Typed, documented classes with explicit `__all__` or property decorators survive introspection far better than dynamic objects.

## Practice

**Problem:** You have a `JobPostingLoader` class that extracts data into `job_postings_fact`. Build a CLI that auto-discovers and documents only the user-facing methods (not `__dict__`, `__class__`, inherited object methods, or private helpers).

```python
class JobPostingLoader:
    """Loads job postings into fact table."""
    
    def __init__(self, source: str):
        self._source = source
        self._buffer = []
    
    def validate(self) -> bool:
        """Check source exists and is readable."""
        pass
    
    def extract(self) -> list[dict]:
        """Fetch job postings."""
        pass
    
    def load(self, records: list[dict]) -> int:
        """Insert into job_postings_fact. Returns row count."""
        pass
    
    def _normalize_salary(self, val: str) -> float:
        """Internal: parse salary string."""
        pass


# Filtered introspection for CLI discovery
def discover_public_methods(obj, exclude_inherited: bool = True) -> list[str]:
    base_attrs = set(dir(object)) if exclude_inherited else set()
    return sorted([
        name for name in dir(obj)
        if not name.startswith('_')
        and callable(getattr(obj, name))
        and name not in base_attrs
    ])

loader = JobPostingLoader(source="s3://jobs")
methods = discover_public_methods(loader)
# Output: ['extract', 'load', 'validate']

# Generate CLI help
for method_name in methods:
    method = getattr(loader, method_name)
    docstring = method.__doc__ or "(no docs)"
    print(f"  {method_name}: {docstring}")
```

## Notes

- **Mistake:** Filtering only `startswith('_')` catches `__init__` but misses inherited `__str__`, `__repr__`. Use `set(dir(object))` as a baseline to exclude true dunders and inherited `object` methods.
- **Inheritance trap:** `dir()` includes all parent-class methods. For strict CLI discovery, compare against `type(obj).__dict__` to surface only methods defined in that class, not superclasses.
- **Better alternative:** Use `__all__` or `@dataclass` with explicit field declarations; they're more maintainable than runtime `dir()` filtering and work across type checkers and documentation generators.
- **Adjacent topics:** Connects to type hints (enable static analysis instead of runtime introspection), `inspect` module (for signature extraction), and `__init_subclass__` (for declarative API design that avoids filtering).
- **Revisit:** How `dir()` ordering and caching affect real-time reflection in long-running pipelines; whether to use `attrs` or `pydantic` for self-describing models instead of manual filtering.
