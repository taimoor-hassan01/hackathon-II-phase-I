# Todo App - Rich Interactive UI

A beginner-friendly command-line todo application with beautiful Rich UI, arrow key navigation, and comprehensive task management features.

## ✨ Features

**Core Functionality:**
- ✅ **Rich Interactive UI** - Beautiful tables, colored output, and formatted panels
- ✅ **Arrow Key Navigation** - Navigate menus with Up/Down arrows, select with Enter
- ✅ **Task Prioritization** - High, Medium, Low priority levels with color coding
- ✅ **Due Dates** - Natural language parsing ("tomorrow", "next week", "2024-12-31")
- ✅ **Categories & Tags** - Organize tasks with categories and multiple tags
- ✅ **Search & Filtering** - Keyword search and advanced multi-criteria filtering
- ✅ **Statistics Dashboard** - Visual progress tracking and breakdowns
- ✅ **Undo Last Action** - Single-level undo for add/delete/update/complete
- ✅ **Enhanced UX** - Help command, confirmations, success/error alerts

**Interactive Experience:**
- 🎯 Guided prompts - No command memorization needed
- ⌨️ Keyboard shortcuts - Up/Down arrows, Enter, Esc
- 🎨 Color-coded display - Priorities, due dates, status
- 📊 Rich formatting - Tables, panels, progress bars
- ✓ Visual feedback - Success/error messages with icons

## 📋 Requirements

- Python 3.11 or higher
- Terminal with Unicode support (Windows Terminal, macOS Terminal, etc.)

## 🚀 Installation

### Quick Setup

```bash
# Clone the repository
git clone <repository-url>
cd todo-app

# Install dependencies
pip install -r requirements.txt

# Run the application
python -m src.rich_menu
```

### Using Virtual Environment (Recommended)

```bash
# Create virtual environment
python -m venv .venv

# Activate virtual environment
# On Windows:
.venv\Scripts\activate
# On macOS/Linux:
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run the application
python -m src.rich_menu
```

## 💡 Usage

### Quick Start

```bash
# Launch the rich interactive menu
python -m src.rich_menu
```

You'll see a beautiful menu with arrow key navigation:

```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ Todo App - Rich Interactive Mode ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛

What would you like to do?
❯ Add todo
  List all todos
  View statistics
  Search todos
  Filter by category
  Filter by tag
  Advanced filter
  Complete todo
  Update todo
  Delete todo
  Undo last action
  Help
  Exit
```

### 📖 Available Commands

#### 1. Add Todo
Create a new todo with optional priority, due date, category, and tags.

**Workflow:**
1. Select "Add todo"
2. Enter title (required)
3. Select priority: High/Medium/Low/None (optional)
4. Enter due date: "tomorrow", "2024-12-31", etc. (optional)
5. Enter category (optional)
6. Enter tags, comma-separated (optional)

**Example:**
```
Title: Finish project proposal
Priority: High
Due date: tomorrow
Category: Work
Tags: urgent, important
✓ Todo added successfully
```

#### 2. List All Todos
Display all todos in a formatted table with ID, status, title, priority, due date, category, and tags.

**Features:**
- Color-coded priorities (🔴 High, 🟡 Medium, 🟢 Low)
- Due date highlighting (overdue, today, upcoming)
- Completion status (✓ complete, ○ incomplete)
- Category and tags display

**Example Output:**
```
┏━━━┳━━━━━━┳━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━┳━━━━━━━━━━━┓
┃ # ┃ ✓    ┃ Title              ┃ Priority┃ Due Date ┃ Category┃ Tags      ┃
┡━━━╇━━━━━━╇━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━╇━━━━━━━━━━━┩
│ 1 │ ○    │ Buy groceries      │ Medium  │ Today    │ Personal│ shopping  │
│ 2 │ ○    │ Finish proposal    │ High    │ Tomorrow │ Work    │ urgent    │
│ 3 │ ✓    │ Call mom           │ Low     │ -        │ Personal│ -         │
└───┴──────┴────────────────────┴─────────┴──────────┴─────────┴───────────┘
Total: 3 todos (1 completed)
```

#### 3. View Statistics
See completion progress, priority breakdown, category breakdown, and overdue count.

**Dashboard:**
```
📊 Todo Statistics Dashboard ━━━━━━━━━━━━━━━━━━━━━━━━━━

Completion Progress
Progress: ████████████░░░░░░░░░░░░░░░░░░ 33%
Total: 3 | Completed: 1 | Incomplete: 2

Priority Breakdown
  High      1
  Medium    1
  Low       1

Category Breakdown
  Work      1
  Personal  2

✓ No overdue tasks
```

#### 4. Search Todos
Search todos by keyword (case-insensitive, partial match).

**Example:**
```
Enter search keyword: project
Found 2 todo(s) matching 'project'
```

#### 5. Filter by Category
Filter todos by category name.

**Example:**
```
Enter category to filter: Work
Found 5 todo(s) in category 'Work'
```

#### 6. Filter by Tag
Filter todos by tag name.

**Example:**
```
Enter tag to filter: urgent
Found 3 todo(s) with tag 'urgent'
```

#### 7. Advanced Filter
Apply multiple filters with AND logic (status + priority + category + tag + due date range).

**Criteria:**
- Status: all, incomplete, completed
- Priority: Any, High, Medium, Low, None
- Category: text input
- Tag: text input
- Due date: Any, Overdue, Today, This week, This month, No due date

**Example:**
```
Filter by status: incomplete
Filter by priority: High
Filter by category: Work
Filter by tag: urgent
Filter by due date: This week
Found 2 todo(s) matching criteria
```

#### 8. Complete Todo
Mark a todo as completed (arrow key selection).

**Workflow:**
1. Select "Complete todo"
2. Arrow keys to select todo
3. Press Enter
✓ Marked as completed

#### 9. Update Todo
Change the title of a todo.

**Workflow:**
1. Select "Update todo"
2. Arrow keys to select todo
3. Enter new title
✓ Updated successfully

#### 10. Delete Todo
Remove a todo permanently (with confirmation).

**Workflow:**
1. Select "Delete todo"
2. Arrow keys to select todo
3. Confirm deletion (Y/n)
✓ Deleted successfully

#### 11. Undo Last Action
Undo the last add/delete/update/complete operation.

**Workflow:**
1. Select "Undo last action"
2. Review what will be undone
3. Confirm undo (Y/n)
✓ Undone successfully

**Supported Actions:**
- Undo add → Removes the added todo
- Undo delete → Restores the deleted todo
- Undo update → Reverts to previous title
- Undo complete → Marks as incomplete

#### 12. Help
Display comprehensive help guide with all commands and keyboard shortcuts.

**Includes:**
- Command descriptions
- Keyboard shortcuts
- Usage tips

#### 13. Exit
Exit the application (with confirmation).

### ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| Up/Down Arrow | Navigate menu options |
| Enter | Select highlighted option |
| Esc | Cancel current operation |
| Ctrl+C | Exit application |

## 🎨 Color Coding

**Priorities:**
- 🔴 High - Red
- 🟡 Medium - Yellow
- 🟢 Low - Green
- ⚪ None - Dim

**Due Dates:**
- 🔴 Overdue - Red, bold
- 🟡 Today - Yellow
- 🔵 Upcoming - Blue
- ⚪ No due date - Dim

**Status:**
- ✓ Completed - Green checkmark
- ○ Incomplete - White circle

## 🧪 Development

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage report
pytest --cov=src --cov-report=term --cov-report=html

# View coverage report
# Open htmlcov/index.html in your browser

# Run specific test category
pytest tests/unit/
pytest tests/integration/
pytest tests/contract/
```

**Test Coverage:** 52% overall (core logic 90%+, UI interactive code excluded)
**Total Tests:** 325 tests
- Unit tests: 267
- Integration tests: 51
- Contract tests: 13

### Project Structure

```
todo-app/
├── src/
│   ├── rich_menu.py           # Rich interactive menu (main entry point)
│   ├── todo.py                # TodoItem entity with validation
│   ├── storage.py             # In-memory storage with CRUD operations
│   ├── cli.py                 # CLI handlers (legacy)
│   ├── exceptions.py          # Custom exception classes
│   ├── services/
│   │   ├── date_parser.py     # Natural language date parsing
│   │   ├── search_filter.py   # Search and filtering logic
│   │   ├── statistics.py      # Statistics calculations
│   │   └── undo_manager.py    # Undo state management
│   └── ui/
│       ├── formatting.py      # Color coding and text formatting
│       ├── panels.py          # Rich panel rendering
│       └── prompts.py         # Interactive prompts
├── tests/
│   ├── unit/                  # Unit tests (267 tests)
│   ├── integration/           # Integration tests (51 tests)
│   └── contract/              # Contract tests (13 tests)
├── specs/                     # Feature specifications
├── history/                   # Development history (PHRs, ADRs)
├── requirements.txt           # Python dependencies
├── pyproject.toml             # Project metadata
└── README.md                  # This file
```

### Dependencies

- **rich** - Terminal UI formatting and rendering
- **questionary** - Interactive prompts with arrow key navigation
- **pytest** - Testing framework
- **pytest-cov** - Coverage reporting

## 🎯 Design Principles

1. **Beginner-Friendly** - No command memorization, guided prompts
2. **Visual Feedback** - Clear success/error messages with icons
3. **Progressive Disclosure** - Simple tasks easy, advanced features available
4. **Keyboard Navigation** - Arrow keys for all selections
5. **Forgiving UX** - Esc to cancel, confirmations for destructive actions

## 📝 Phase 1 Limitations

- Data is stored in-memory only (lost when program exits)
- No file persistence or databases
- CLI interface only (no web or GUI)
- Single-user application

## 🚧 Future Enhancements

Potential future phases could add:
- File persistence (JSON, SQLite)
- Recurring tasks
- Task dependencies
- Multi-user support
- Web interface
- Mobile app

## 📄 License

MIT License - See LICENSE file for details

## 🤝 Contributing

This is a learning project demonstrating:
- Spec-Driven Development (SDD)
- Test-Driven Development (TDD)
- Rich terminal UI design
- Interactive CLI patterns
- Progressive feature development

## 🙏 Acknowledgments

Built with:
- [Rich](https://github.com/Textualize/rich) - Beautiful terminal formatting
- [Questionary](https://github.com/tmbo/questionary) - Interactive prompts
- [Pytest](https://docs.pytest.org/) - Testing framework
