# Backend Code Index

Generated from static inspection of the Django backend. This is a searchable reference for declarations, endpoints, and text-based usages.

Important: usage lists are static textual references, not guaranteed runtime call graphs. They are useful for quick context and navigation without guessing behavior.

## Files

- [[endpoints|Endpoints]]
- [[declarations-all|All Declarations]]
- [[classes|Classes]]
- [[migration-classes|Migration Classes]]
- [[functions|Functions]]
- [[methods|Methods]]
- [[by-app|By App]]

## Counts

- Python files scanned: 264
- Classes: 251
- Top-level functions: 468
- Methods: 355
- URL/WebSocket route declarations: 80

## Readability Note

Tables were converted to vertical blocks/lists so the notes do not require horizontal scrolling in Obsidian. Use search by symbol, route, class, function, method, or app name.

## Why Some Usages Say No References

A lot of Django code is called by framework convention, not by an explicit function call in your source. Examples: DRF calls `get()`, `post()`, `get_queryset()`, `validate()`, and `perform_create()`; Channels calls `connect()` and event handlers; Django management commands call `handle()`; Celery workers call registered `@shared_task` functions.

Open [[framework-called-declarations]] and [[endpoint-view-mapping]] when a declaration has no direct static references.
