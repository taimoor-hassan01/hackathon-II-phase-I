# Code Structure & Function Reference

## 🏗️ Directory Tree with File Descriptions

```
Todo-Console-App-main/
│
├── main.py (59 lines)
│   └─ Entry point for basic interactive menu mode
│      Functions: main()
│      Used with: python main.py
│
├── src/
│   │
│   ├── main.py (88 lines)
│   │   └─ CLI argument parser and command dispatcher
│   │      Functions: main()
│   │      Used with: python src/main.py add "task"
│   │
│   ├── cli.py (166 lines)
│   │   └─ Command-line interface handlers
│   │      Functions: 
│   │        - create_parser()
│   │        - handle_add(storage, title)
│   │        - handle_list(storage)
│   │        - handle_complete(storage, todo_id)
│   │        - handle_delete(storage, todo_id)
│   │        - handle_update(storage, todo_id, new_title)
│   │
│   ├── todo.py (82 lines)
│   │   └─ TodoItem data model with validation
│   │      Classes:
│   │        - TodoItem (dataclass)
│   │          Properties: id, title, completed, priority, due_date, 
│   │                     category, tags, created_date, updated_date
│   │          Methods: __post_init__() for validation
│   │
│   ├── storage.py (156 lines)
│   │   └─ In-memory CRUD storage system
│   │      Classes:
│   │        - TodoStorage
│   │      Methods:
│   │        - add(title: str) -> TodoItem
│   │        - list_all() -> List[TodoItem]
│   │        - get_by_id(todo_id) -> TodoItem
│   │        - update(todo_id, new_title) -> TodoItem
│   │        - complete(todo_id) -> TodoItem
│   │        - delete(todo_id) -> None
│   │        - _restore_todo(todo) -> None (for undo)
│   │
│   ├── exceptions.py
│   │   └─ Custom exception classes
│   │      Classes:
│   │        - TodoError (base)
│   │        - ValidationError
│   │        - NotFoundError
│   │        - InvalidInputError
│   │
│   ├── interactive_menu.py
│   │   └─ Basic interactive menu (text-based)
│   │      Functions:
│   │        - display_menu()
│   │        - get_menu_choice()
│   │        - interactive_add(storage)
│   │        - interactive_list(storage)
│   │        - interactive_complete(storage)
│   │        - interactive_update(storage)
│   │        - interactive_delete(storage)
│   │
│   ├── rich_menu.py (632 lines) ⭐ MAIN UI
│   │   └─ Rich interactive menu with arrow keys
│   │      Functions:
│   │        - show_welcome()
│   │        - show_main_menu() -> Optional[str]
│   │        - display_todos_table(todos)
│   │        - handle_operation_error(error)
│   │        - show_success_message(message)
│   │        - run_interactive_menu()
│   │
│   ├── services/
│   │   │
│   │   ├── date_parser.py
│   │   │   └─ Natural language date parsing
│   │   │      Functions:
│   │   │        - parse_due_date(date_str: str) -> Optional[date]
│   │   │      Classes:
│   │   │        - DateParseError (exception)
│   │   │      Supports: "tomorrow", "next week", "2025-12-31", "next Friday"
│   │   │
│   │   ├── search_filter.py
│   │   │   └─ Search and filter operations
│   │   │      Functions:
│   │   │        - search_todos(todos, keyword) -> List[TodoItem]
│   │   │        - filter_by_category(todos, category) -> List[TodoItem]
│   │   │        - filter_by_priority(todos, priority) -> List[TodoItem]
│   │   │        - filter_by_tag(todos, tag) -> List[TodoItem]
│   │   │        - advanced_filter(todos, criteria) -> List[TodoItem]
│   │   │
│   │   ├── statistics.py
│   │   │   └─ Statistics and analytics
│   │   │      Functions:
│   │   │        - calculate_stats(todos) -> dict
│   │   │        - get_breakdown_by_priority(todos) -> dict
│   │   │        - get_breakdown_by_category(todos) -> dict
│   │   │        - get_breakdown_by_tag(todos) -> dict
│   │   │        - get_due_date_analysis(todos) -> dict
│   │   │
│   │   └── undo_manager.py
│   │       └─ Undo/redo functionality
│   │          Classes:
│   │            - UndoManager
│   │          Methods:
│   │            - record_state(operation, todo)
│   │            - undo() -> TodoItem
│   │            - has_undo() -> bool
│   │
│   └── ui/
│       │
│       ├── formatting.py
│       │   └─ Rich table and text formatting
│       │      Functions:
│       │        - render_task_table(todos) -> Table
│       │        - render_todo_details(todo) -> Panel
│       │        - format_priority(priority) -> str
│       │        - format_date(date) -> str
│       │
│       ├── panels.py
│       │   └─ Rich panel components
│       │      Functions:
│       │        - create_welcome_panel() -> Panel
│       │        - create_error_panel(message) -> Panel
│       │        - create_success_panel(message) -> Panel
│       │        - create_stats_panel(stats) -> Panel
│       │
│       └── prompts.py
│           └─ Interactive prompts with questionary
│              Functions:
│                - prompt_task_selection(todos) -> TodoItem
│                - prompt_title_input(message) -> str
│                - prompt_priority_selection() -> str
│                - prompt_date_input() -> Optional[date]
│                - prompt_category_input() -> str
│                - prompt_tags_input() -> List[str]
│                - prompt_confirmation(message) -> bool
│
├── tests/
│   ├── unit/
│   │   ├── test_todo.py
│   │   ├── test_storage.py
│   │   ├── test_date_parser.py
│   │   ├── test_search_filter.py
│   │   ├── test_statistics.py
│   │   ├── test_undo_manager.py
│   │   ├── test_menu.py
│   │   ├── test_ui_panels.py
│   │   └── test_ui_prompts.py
│   │
│   ├── integration/
│   │   ├── test_commands.py
│   │   ├── test_interactive.py
│   │   └── test_rich_workflows.py
│   │
│   └── contract/
│       ├── test_filter_contracts.py
│       └── test_undo_contracts.py
│
└── specs/
    ├── 001-todo-cli-core/
    ├── 002-update-todo/
    ├── 003-interactive-menu/
    └── 004-rich-ui-enhanced/
```

---

## 🔧 Core Classes & Methods

### TodoItem (Data Model)
```python
@dataclass
class TodoItem:
    id: int                                    # Unique identifier
    title: str                                 # Task description (1-200 chars)
    completed: bool = False                    # Is task done?
    priority: Optional[str] = None             # High/Medium/Low
    due_date: Optional[date] = None            # Deadline
    category: Optional[str] = None             # Category name
    tags: List[str] = field(default_factory=list)  # Multiple tags
    created_date: datetime = field(default_factory=datetime.now)
    updated_date: datetime = field(default_factory=datetime.now)
    
    def __post_init__(self):                   # Validation logic
        # - Check title not empty
        # - Check title <= 200 chars
        # - Validate other fields
        pass
```

### TodoStorage (CRUD Operations)
```python
class TodoStorage:
    def __init__(self):
        self.todos: dict[int, TodoItem] = {}   # Dictionary storage
        self.next_id: int = 1                   # ID counter
    
    def add(self, title: str) -> TodoItem:
        # Creates TodoItem, stores it, increments ID
        
    def list_all(self) -> List[TodoItem]:
        # Returns all todos sorted by ID
        
    def update(self, todo_id: int, new_title: str) -> TodoItem:
        # Updates title, returns updated todo
        
    def complete(self, todo_id: int) -> TodoItem:
        # Marks as complete, returns updated todo
        
    def delete(self, todo_id: int) -> None:
        # Removes from storage
        
    def _restore_todo(self, todo: TodoItem) -> None:
        # For undo operations
```

### UndoManager (Undo Functionality)
```python
class UndoManager:
    def record_state(self, operation: str, todo: TodoItem):
        # Records state before operation (add/update/delete/complete)
    
    def undo(self) -> TodoItem:
        # Reverts last operation
    
    def has_undo(self) -> bool:
        # Check if undo is available
```

---

## 🔄 Operation Flow Diagrams

### Add Todo Flow
```
User Input → UI/Prompts → Validation → Storage.add() → TodoItem Created
                         (TodoItem.__post_init__)
```

### Update Todo Flow
```
User Input → UI/Prompts → Validation → Storage.update() → TodoItem Updated
                         (TodoItem.__post_init__)
```

### Search/Filter Flow
```
User Input → Service.search_todos() / filter_by_category() / etc.
           → Returns filtered List[TodoItem]
           → UI displays results
```

### Statistics Flow
```
Storage.list_all() → Service.calculate_stats() → Statistics dict
                  → UI renders dashboard
```

### Undo Flow
```
Operation happens → UndoManager.record_state() → Operation continues
User chooses Undo → UndoManager.undo() → Reverts operation
                  → Storage._restore_todo()
```

---

## 📝 Key Function Signatures

### Storage Layer
```python
storage = TodoStorage()
todo = storage.add("Task title")                    # -> TodoItem
todos = storage.list_all()                          # -> List[TodoItem]
updated = storage.update(1, "New title")            # -> TodoItem
completed = storage.complete(1)                     # -> TodoItem
storage.delete(1)                                   # -> None
```

### Service Layer - Date Parsing
```python
from src.services.date_parser import parse_due_date

date_obj = parse_due_date("tomorrow")               # -> date(2026, 1, 3)
date_obj = parse_due_date("next Friday")            # -> date(2026, 1, 2)
date_obj = parse_due_date("2025-12-31")             # -> date(2025, 12, 31)
```

### Service Layer - Search & Filter
```python
from src.services.search_filter import *

results = search_todos(todos, "project")            # -> List[TodoItem]
results = filter_by_category(todos, "Work")         # -> List[TodoItem]
results = filter_by_priority(todos, "High")         # -> List[TodoItem]
results = filter_by_tag(todos, "urgent")            # -> List[TodoItem]
```

### Service Layer - Statistics
```python
from src.services.statistics import calculate_stats

stats = calculate_stats(todos)                       # -> {
                                                    #   "total": 4,
                                                    #   "completed": 2,
                                                    #   "pending": 2,
                                                    #   "completion_percentage": 50
                                                    # }
```

### Service Layer - Undo
```python
from src.services.undo_manager import UndoManager

undo_mgr = UndoManager()
undo_mgr.record_state("add", todo)
undo_mgr.record_state("update", old_todo)
if undo_mgr.has_undo():
    undo_mgr.undo()
```

### UI Layer - Formatting
```python
from src.ui.formatting import render_task_table

table = render_task_table(todos)                     # -> Rich Table object
# Display with: console.print(table)
```

### UI Layer - Prompts
```python
from src.ui.prompts import *

title = prompt_text_input("Enter task title: ")      # -> str
priority = prompt_priority_selection()                # -> str
category = prompt_text_input("Category: ")           # -> str
due_date = prompt_date_input("Due date: ")           # -> Optional[date]
confirm = prompt_confirmation("Delete task?")        # -> bool
```

---

## 🎯 Example Usage Code

### Basic Add & List
```python
from src.storage import TodoStorage

storage = TodoStorage()

# Add todos
todo1 = storage.add("Buy milk")
todo2 = storage.add("Finish report")

# List all
todos = storage.list_all()
for todo in todos:
    print(f"ID:{todo.id} - {todo.title}")
```

### With Advanced Features
```python
from src.storage import TodoStorage
from src.todo import TodoItem
from datetime import date

storage = TodoStorage()

# Create with metadata
todo = TodoItem(
    id=1,
    title="Fix critical bug",
    priority="High",
    category="Work",
    tags=["bug", "urgent"],
    due_date=date(2026, 1, 15)
)
storage._restore_todo(todo)

# Search
from src.services.search_filter import search_todos
results = search_todos(storage.list_all(), "bug")

# Statistics
from src.services.statistics import calculate_stats
stats = calculate_stats(storage.list_all())
print(f"Total: {stats['total']}, Completed: {stats['completed']}")
```

---

## 🧪 Test Organization

| Test File | Purpose | Key Test Cases |
|-----------|---------|-----------------|
| `test_todo.py` | TodoItem validation | Empty title, long title, valid title |
| `test_storage.py` | CRUD operations | Add, list, update, complete, delete |
| `test_date_parser.py` | Date parsing | "tomorrow", "next week", exact dates |
| `test_search_filter.py` | Search/filter | By keyword, category, priority, tag |
| `test_statistics.py` | Statistics | Counts, percentages, breakdowns |
| `test_undo_manager.py` | Undo | Record, undo, multiple undos |
| `test_menu.py` | Menu logic | Option selection, navigation |
| `test_formatting.py` | UI formatting | Table rendering, color coding |
| `test_ui_prompts.py` | Prompts | Input validation, selection |

---

## 📊 Code Metrics

| Metric | Value |
|--------|-------|
| Total Lines (all files) | 3000+ |
| Core Source Lines | 1500+ |
| Test Lines | 1500+ |
| Number of Modules | 15+ |
| Number of Classes | 10+ |
| Number of Functions | 100+ |
| Test Coverage | 80%+ |

---

## 🚀 Execution Paths

### Path 1: Interactive Menu (Recommended)
```
python -m src.rich_menu
  → src/rich_menu.py:main()
  → Show welcome panel
  → Loop: Show menu → Get user choice → Handle operation
  → Operations use src/storage.py and src/services/
  → UI updates via src/ui/
```

### Path 2: CLI Mode
```
python src/main.py add "task"
  → src/main.py:main()
  → Parse arguments via src/cli.py
  → Route to handler (handle_add, handle_list, etc.)
  → Use src/storage.py for operations
  → Print results to stdout
```

### Path 3: Basic Interactive
```
python main.py
  → main.py:main()
  → Show numbered menu via src/interactive_menu.py
  → Get user choice
  → Handle operation
  → Use src/storage.py
```

---

## 🔗 Module Dependencies

```
rich_menu.py (main UI)
├── storage.py (CRUD)
├── ui/formatting.py (table rendering)
├── ui/prompts.py (interactive input)
├── ui/panels.py (visual components)
├── services/date_parser.py (smart dates)
├── services/search_filter.py (search/filter)
├── services/statistics.py (analytics)
└── services/undo_manager.py (undo feature)

cli.py
├── storage.py
└── exceptions.py

storage.py
├── todo.py (data model)
└── exceptions.py

todo.py
└── exceptions.py

services/*
└── (independent, can be used standalone)

ui/*
├── Rich library (external)
├── Questionary library (external)
└── (independent of core logic)
```

---

Generated: January 2, 2026
