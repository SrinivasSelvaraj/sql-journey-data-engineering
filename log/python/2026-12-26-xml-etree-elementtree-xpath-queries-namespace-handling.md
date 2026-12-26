---
date: 2026-12-26
phase: python
topic: xml.etree.ElementTree: XPath queries, namespace handling
---

# xml.etree.ElementTree: XPath queries, namespace handling

*Python for data engineering*

## Concept

**xml.etree.ElementTree** (ET) is Python's built-in XML parser that lets you traverse and query tree structures using XPath expressions. XPath is a query language for XML: `//job[@id='123']/title` selects all `title` elements inside any `job` with `id='123'`. Namespace handling is critical because real-world XML often declares prefixes like `<job xmlns="http://example.com/jobs">`, and without proper namespace registration, your XPath queries silently return empty results.

When building data pipelines that consume XML feeds (job boards, APIs, config files), you'll encounter both flat structures and deeply nested hierarchies. Without XPath, you're forced to iterate manually through `.findall()` chains; with it, you write declarative queries. Without namespace awareness, your pipeline breaks silently—the element exists in the tree but your query doesn't match because the parser treats `job:title` and `title` as different names.

Robustness requires: (1) registering namespaces before querying, (2) gracefully handling missing elements (`.findtext()` returns `None` by default), (3) type-converting extracted text, and (4) validating structure before extraction. Skipping these turns a data pipeline into a brittle script that crashes on slightly malformed input.

## Practice

**Problem:** Parse a job posting XML feed where postings are nested under a namespace. Extract `job_id`, `job_title_short`, `salary_year_avg`, and `job_work_from_home` into rows suitable for `job_postings_fact`. Handle missing salary fields gracefully.

```python
import xml.etree.ElementTree as ET
from datetime import datetime
from typing import List, Dict, Optional

def parse_job_postings_xml(xml_path: str) -> List[Dict[str, Optional[str]]]:
    """Extract job postings from XML with namespace support."""
    
    tree = ET.parse(xml_path)
    root = tree.getroot()
    
    # Register namespace to avoid "no matches" on queries
    ns = {'jobs': 'http://example.com/jobs'}
    ET.register_namespace('jobs', ns['jobs'])
    
    rows = []
    
    # XPath query: find all posting elements regardless of nesting depth
    for posting in root.findall('.//jobs:posting', ns):
        job_id = posting.findtext('jobs:id', default=None, namespaces=ns)
        job_title = posting.findtext('jobs:title', default=None, namespaces=ns)
        salary_text = posting.findtext('jobs:salary_year_avg', default=None, namespaces=ns)
        work_from_home_text = posting.findtext('jobs:work_from_home', default='false', namespaces=ns)
        
        # Type conversion with validation
        try:
            salary_year_avg = int(salary_text) if salary_text else None
        except (ValueError, TypeError):
            salary_year_avg = None
        
        job_work_from_home = work_from_home_text.lower() in ('true', '1', 'yes')
        
        # Skip incomplete records
        if not job_id or not job_title:
            continue
        
        rows.append({
            'job_id': job_id,
            'job_title_short': job_title,
            'salary_year_avg': salary_year_avg,
            'job_work_from_home': job_work_from_home,
            'job_posted_date': datetime.now().date(),
            'job_location': posting.findtext('jobs:location', default='Unknown', namespaces=ns)
        })
    
    return rows
```

## Notes

- **Namespace gotcha:** Always call `register_namespace()` *before* querying; pass `namespaces=ns` to every XPath call, not just the first one. Missing it once silently breaks the whole query.
- **XPath expressions:** `//` searches anywhere (slow on huge trees), `/` is direct children only (fast). Use `.//` to search from current node. Test complex XPath in an online validator before embedding in code.
- **Validation chain:** Extract → type-convert → validate → insert. Each step should handle `None` explicitly; use `default=` parameters and try–except blocks, not assertions.
- **Connects to:** schema validation (XSD), lxml (faster alternative for large XML), JSON as a simpler alternative for new pipelines, and SQL `CAST` for type coercion on the warehouse side.
- **Revisit:** ET's `.iter()` for memory-efficient streaming of huge XML files; difference between `Element`, `ElementTree`, and `.getroot()`; and when to use `ET.fromstring()` (string input) vs. `ET.parse()` (file I/O).
