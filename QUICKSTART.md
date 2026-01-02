# Todo Console App - Quick Start Guide

## ⚡ 60-Second Overview

**What is this?** A command-line Todo management application with a beautiful interactive interface.

**How to run it:**
```bash
python -m src.rich_menu    # Best experience - arrow key navigation + colors
python main.py              # Basic interactive menu
python src/main.py add "task"  # Command-line mode
```

**What can it do:**
- ✅ Add, list, update, delete, complete todos
- 🎯 Priority levels (High/Medium/Low)
- 📅 Smart dates ("tomorrow", "next Friday", etc.)
- 🏷️ Categories and tags
- 🔍 Search and filtering
- 📊 Statistics dashboard
- ↩️ Undo last action

---

## 🎮 Try It Now (Interactive Menu)

```bash
python -m src.rich_menu
```

This shows:
```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ Todo App - Rich Interactive  ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛

What would you like to do?
❯ Add todo
  List all todos
  View statistics
  Search todos
  ... more options ...
```

**Use arrow keys (↑↓) to navigate, Enter to select, Esc to cancel**

---

## 📝 Command-Line Examples

### Add a Todo
```bash
python src/main.py add "Buy groceries"
```

### List All Todos
```bash
python src/main.py list
```

### Mark as Complete
```bash
python src/main.py complete 1
```

### Delete a Todo
```bash
python src/main.py delete 1
```

### Update Title
```bash
python src/main.py update 1 "New title"
```

---

## 📁 Key Files

| File | Purpose |
|------|---------|
| `src/rich_menu.py` | ⭐ Main interactive UI (use this!) |
| `src/storage.py` | Data storage (CRUD operations) |
| `src/todo.py` | Data model and validation |
| `src/services/` | Business logic (date parser, search, stats) |
| `src/ui/` | UI components (formatting, prompts, panels) |

---

## 🏗️ How It Works

```
User Input
    ↓
UI Layer (interactive menu / CLI)
    ↓
Service Layer (date parsing, search, statistics)
    ↓
Storage Layer (CRUD operations)
    ↓
Data Model (TodoItem)
    ↓
Output/Display
```

### Example: Adding a Todo

1. **User selects "Add todo"** from menu
2. **UI prompts** for title, priority, due date, category, tags
3. **Input validated** by TodoItem class
4. **Storage.add()** creates TodoItem and stores it
5. **Success message** displayed with new todo ID

---

## 🧪 Run Tests

```bash
# All tests
pytest tests/ -v

# Specific test file
pytest tests/unit/test_storage.py -v

# With coverage report
pytest --cov=src tests/

# Only unit tests
pytest tests/unit/ -v
```

---

## 📚 Project Structure

```
src/
├── rich_menu.py          ⭐ Interactive UI (632 lines)
├── storage.py            Storage/CRUD (156 lines)
├── todo.py               Data model (82 lines)
├── cli.py                CLI mode (166 lines)
├── exceptions.py         Custom exceptions
├── interactive_menu.py    Basic menu
├── services/
│   ├── date_parser.py    Natural language dates
│   ├── search_filter.py  Search & filtering
│   ├── statistics.py     Dashboard stats
│   └── undo_manager.py   Undo functionality
└── ui/
    ├── formatting.py     Table rendering
    ├── panels.py         Rich UI components
    └── prompts.py        Interactive prompts

tests/
├── unit/                 Unit tests
├── integration/          Integration tests
└── contract/             Contract tests

specs/                     Detailed specifications
history/                   Development history
```

---

## 🎯 Features Demonstrated

### CRUD Operations
```
Create:  storage.add("Task")
Read:    storage.list_all()
Update:  storage.update(1, "New title")
Delete:  storage.delete(1)
```

### Rich Metadata
```
Priority:   High, Medium, Low
Due Dates:  "tomorrow", "next week", "2025-12-31"
Category:   "Work", "Personal", etc.
Tags:       ["urgent", "bug", "feature"]
```

### Data Validation
- ❌ Empty titles rejected
- ❌ Titles > 200 chars rejected
- ✅ Date parsing for natural language
- ✅ Custom exception handling

### Advanced Features
- 🔍 Search by keyword
- 🏷️ Filter by category, priority, tags
- 📊 Statistics dashboard (total, completed, pending)
- ↩️ Undo last action
- 🎨 Rich colored output

---

## 🔍 Code Examples

### Simple CRUD
```python
from src.storage import TodoStorage

storage = TodoStorage()

# Add
todo = storage.add("Buy milk")
print(f"Created: {todo.title} (ID: {todo.id})")

# List
todos = storage.list_all()
for t in todos:
    print(f"[{t.id}] {t.title}")

# Update
updated = storage.update(1, "Buy milk and eggs")
print(f"Updated: {updated.title}")

# Complete
completed = storage.complete(1)
print(f"Completed: {completed.title}")

# Delete
storage.delete(1)
print("Deleted")
```

### With Services
```python
from src.storage import TodoStorage
from src.services.search_filter import search_todos
from src.services.statistics import calculate_stats

storage = TodoStorage()
storage.add("Buy groceries")
storage.add("Fix bug #123")
storage.add("Call mom")

# Search
results = search_todos(storage.list_all(), "buy")
print(f"Found: {[t.title for t in results]}")

# Statistics
stats = calculate_stats(storage.list_all())
print(f"Total: {stats['total']}, Done: {stats['completed']}")
```

---

## 🚀 Getting Started Checklist

- [ ] Read this Quick Start Guide
- [ ] Read PROJECT_OVERVIEW.md for detailed overview
- [ ] Run: `python -m src.rich_menu`
- [ ] Try adding a todo
- [ ] Try listing todos
- [ ] Try searching/filtering
- [ ] Look at PROJECT_OVERVIEW.md for architecture
- [ ] Look at CODE_STRUCTURE.md for technical details
- [ ] Run tests: `pytest tests/ -v`
- [ ] Explore the source code in `src/`

---

## 📖 Documentation Files

1. **QUICKSTART.md** (this file)
   - Fast overview
   - How to run
   - Quick examples

2. **PROJECT_OVERVIEW.md**
   - Complete project description
   - Features breakdown
   - Architecture overview
   - Learning value

3. **COMPLETE_ANALYSIS.md**
   - Detailed analysis
   - Demonstration output
   - Design principles
   - Development phases

4. **CODE_STRUCTURE.md**
   - Complete code reference
   - Function signatures
   - Class descriptions
   - Dependency diagram

5. **README.md** (original)
   - Official documentation
   - Installation
   - Usage examples
   - Feature list

---

## 💡 Tips

1. **Best interface:** Use `python -m src.rich_menu` for the full experience
2. **Learning:** Start with `src/todo.py` → `src/storage.py` → `src/rich_menu.py`
3. **Testing:** Run `pytest tests/unit/` to see all feature tests
4. **Development:** Check `specs/` folder for detailed requirements
5. **History:** Check `history/prompts/` to see how project evolved

---

## ❓ Common Questions

**Q: How is data stored?**
A: In-memory dictionary. Data is lost when the program exits.

**Q: Can I add priority and due dates?**
A: Yes! The data model supports all these. The CLI has basic support; rich_menu has full support.

**Q: How do I search for todos?**
A: In rich_menu, select "Search todos" and enter keywords.

**Q: Can I undo changes?**
A: Yes! Rich menu has "Undo last action" option.

**Q: How many todos can it handle?**
A: Limited only by RAM. Tested with 1000+ todos.

**Q: Is there a database backend?**
A: No, this is in-memory only. It's a demo/educational project.

---

## 🎓 What You'll Learn

- **Python**: Classes, dataclasses, type hints, exceptions
- **Architecture**: Separation of concerns, service layer pattern
- **Testing**: Unit tests, integration tests, test coverage
- **CLI Development**: Argparse, interactive prompts, rich formatting
- **Data Validation**: Input validation, error handling
- **API Design**: Clean interfaces, CRUD operations

---

## 📞 Next Steps

1. Try the interactive menu: `python -m src.rich_menu`
2. Read PROJECT_OVERVIEW.md for architecture
3. Read CODE_STRUCTURE.md for code reference
4. Explore src/ directory
5. Run tests: `pytest tests/ -v`
6. Check specs/ for detailed requirements

---

**Happy coding! 🚀**

For detailed technical information, see CODE_STRUCTURE.md
For architecture and design, see PROJECT_OVERVIEW.md
For comprehensive analysis, see COMPLETE_ANALYSIS.md
