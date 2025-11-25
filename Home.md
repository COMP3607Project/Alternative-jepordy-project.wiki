# Jeopardy Game Project Documentation

## Introduction

For this project, we were tasked with creating a Jeopardy-style game application using design patterns taught in class while maintaining SOLID design principles. The game was built to load questions from multiple file formats (CSV, JSON, XML), allow multiple players to compete, track game events, and generate comprehensive game reports in various formats.

**Team Members:** 
- Henry Sylvester
- Phineas Munroe
- Keddisha McIntyre

**Project Scope:** A command-line interface (CLI) Jeopardy game that demonstrates practical application of design patterns including Observer, Strategy, State, and Factory Method while adhering to SOLID principles.

---

## Design

Throughout this project, we implemented several design patterns - **Observer**, **Strategy**, **State**, and **Factory Method** - while maintaining SOLID principles to ensure our code is maintainable, extensible, and follows industry best practices.

### Observer Pattern

**Implementation:** `Logger` observes `Game` through the `GameObserver` interface.

**Justification:** The Observer pattern was chosen to decouple event logging from game logic. The `Logger` class implements `GameObserver` and automatically receives notifications whenever significant game events occur (player joins, question answered, game starts/ends, report generated).

**Benefits:**
- **Single Responsibility Principle (SRP):** The `Game` class focuses solely on game flow and state management, while `Logger` is responsible only for recording events to CSV files.
- **Open/Closed Principle (OCP):** New observers (e.g., a UI notifier, database logger, or analytics tracker) can be added without modifying the `Game` class.
- **Loose Coupling:** `Game` doesn't need to know implementation details of its observers; it simply calls `notifyObservers()`.

**Key Classes:**
- `GameObserver` (interface) - Defines the `update(GameEvent event)` contract
- `Logger` (concrete observer) - Implements logging to `game_event_log.csv`
- `Game` (subject) - Maintains list of observers and notifies them of events
- `GameEvent` - Encapsulates event data using Builder pattern

---

### Strategy Pattern

**Implementation:** `ReportGenerator` uses interchangeable `ReportStrategy` implementations (`TxtReportStrategy`, `DocxReportStrategy`, `PDFReportStrategy`).

**Justification:** The Strategy pattern was chosen to enable dynamic selection of report formats at runtime without modifying existing code. This allows the game to generate reports in different formats based on user preference.

**Benefits:**
- **Open/Closed Principle (OCP):** New report formats can be added by creating new strategy classes without changing `ReportGenerator` or existing strategies.
- **Single Responsibility Principle (SRP):** Each strategy class is responsible for only one format type.
- **Flexibility:** The report format can be chosen at runtime through the `generateReport(format, filename)` method.

**Key Classes:**
- `ReportStrategy` (interface) - Defines `generateReport(players, turns, filename)` contract
- `TxtReportStrategy` - Generates plain text reports with formatted tables
- `DocxReportStrategy` - Generates Microsoft Word format reports (placeholder implementation)
- `PDFReportStrategy` - Generates PDF format reports (placeholder implementation)
- `ReportGenerator` (context) - Uses the selected strategy to generate reports

**Usage:**
```java
game.generateReport("txt", "game_report");  // Uses TxtReportStrategy
game.generateReport("pdf", "game_report");  // Uses PDFReportStrategy
```

---

### State Pattern

**Implementation:** Turn flow management through `TurnState` interface with concrete states: `PresentQuestion`, `EvaluateAnswer`, and `UpdateScore`.

**Justification:** The State pattern was chosen to manage the complex turn flow in the game. Each turn goes through distinct phases (presenting question → evaluating answer → updating score), and the State pattern encapsulates the behavior for each phase.

**Benefits:**
- **Single Responsibility Principle (SRP):** Each state class handles only one phase of the turn.
- **Liskov Substitution Principle (LSP):** All state classes can be used interchangeably through the `TurnState` interface.

**Key Classes:**
- `TurnState` (interface) - Defines `handle(Game game)` contract
- `PresentQuestion` - Displays the selected question to the player
- `EvaluateAnswer` - Accepts and validates the player's answer
- `UpdateScore` - Updates the player's score based on correctness

**State Flow:**
```
PresentQuestion → EvaluateAnswer → UpdateScore → Next Turn
```

---

### Factory Method Pattern

**Implementation:** `GameLoaderFactory` creates appropriate `GameLoader` instances based on file type.

**Justification:** The Factory Method pattern was chosen to handle the creation of different file loaders without cluttering the main game logic with conditional statements. This prevents code smell from multiple if-else statements and maintains clean separation of concerns.

**Benefits:**
- **Single Responsibility Principle (SRP):** `GameLoaderFactory` is responsible only for creating loaders, while each loader handles only its specific file format.
- **Open/Closed Principle (OCP):** New file formats (e.g., XML, JSON) can be supported by adding new loader classes without modifying the factory or existing loaders.
- **Dependency Inversion Principle (DIP):** Game depends on the `GameLoader` interface, not concrete implementations.

**Key Classes:**
- `GameLoaderFactory` - Creates appropriate loader based on file extension
- `GameLoader` (interface) - Defines `load(filename)` contract
- `CSVGameLoader` - Loads questions from CSV files
- `JSONGameLoader` - Loads questions from JSON files using Jackson library
- `XMLGameLoader` - Loads questions from XML files using Jackson XML

---
### Singleton Pattern

**Implementation:** The `Game` class implements the Singleton pattern.

**Justification:** Ensures only one game instance exists at a time, preventing conflicts in game state management. Multiple game instances could lead to:
- Conflicting player scores
- Duplicate event logging
- Inconsistent game state


### Builder Pattern

**Implementation:** The `GameEvent` class uses the Builder pattern.

**Justification:** Constructing event objects with many optional parameters becomes more readable and maintainable. The Builder pattern allows:
- Clearer code when creating events
- Optional parameters without telescoping constructors
- Immutable event objects
- Validation before object creation

---
## SOLID Principles Application

### Single Responsibility Principle (SRP)

Each class in our system has one well-defined responsibility:

- **`Game`** - Manages game flow only
- **`Logger`** - Handles event logging only
- **`ReportGenerator`** - Delegates report generation to strategies
- **Each `ReportStrategy`** - Handles one specific format (TXT, DOCX, or PDF)
- **Each `GameLoader`** - Handles one specific file format (CSV, JSON, or XML)
- **`Gameboard`** - Manages categories and questions display
- **`Player`** - Manages player state and score
- **`Category`** - Contains questions for a specific category
- **`Questions`** - Represents a single question with options and answer

### Open/Closed Principle (OCP)

Our system is open for extension but closed for modification:

- **New observers** can be added without modifying `Game` class
- **New report formats** can be added without modifying `ReportGenerator`
- **New file formats** can be added without modifying `GameLoaderFactory`
- **New turn states** can be added without modifying existing states

**Example:** To add Excel report support, we only need to create a new `ExcelReportStrategy` class implementing `ReportStrategy` interface - no changes to existing code.

### Liskov Substitution Principle (LSP)

All implementations can substitute their base types without affecting correctness:

- All `GameObserver` implementations can substitute each other
- All `ReportStrategy` implementations are interchangeable
- All `GameLoader` implementations are interchangeable
- All `TurnState` implementations are interchangeable

**Example:** Any `ReportStrategy` can be passed to `ReportGenerator` and it will work correctly.

### Interface Segregation Principle (ISP)

Interfaces are focused and minimal, requiring only necessary methods:

- **`GameObserver`** - Only requires `update(GameEvent event)`
- **`ReportStrategy`** - Only requires `generateReport(players, turns, filename)`
- **`GameLoader`** - Only requires `load(filename)`
- **`TurnState`** - Only requires `handle(Game game)`

Classes implement only the interfaces they actually need, preventing "fat interfaces."

### Dependency Inversion Principle (DIP)

High-level modules depend on abstractions, not concrete implementations:

- **`Game`** depends on `GameObserver` interface, not concrete `Logger`
- **`ReportGenerator`** depends on `ReportStrategy` interface, not concrete strategies
- **Game loading** depends on `GameLoader` interface, not concrete loaders
- **Turn management** depends on `TurnState` interface, not concrete states

This allows for easy testing (mock implementations) and flexibility.


---


The use of Observer, Strategy, State, and Factory Method patterns provides a robust foundation that can be easily extended for future requirements while keeping the codebase clean and manageable.

---


