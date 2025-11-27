# Jeopardy Game - Implementation Guide

## Table of Contents
1. [System Overview](#system-overview)
2. [Build & Run Instructions](#build--run-instructions)
3. [File Format Specifications](#file-format-specifications)
4. [Architecture & Design Patterns](#architecture--design-patterns)
5. [Game Flow](#game-flow)
6. [Output Files](#output-files)
7. [Testing](#testing)

---

## System Overview

A multi-player Jeopardy-style trivia game built with Java 11 using Maven. The system demonstrates SOLID principles and multiple design patterns including Singleton, Observer, Strategy, Factory, State, and Command patterns.

### Key Features
- **Multiple Data Format Support**: CSV, JSON, XML question files
- **Interactive Gameplay**: 1-4 players, category selection, scoring
- **Event Logging**: Process mining CSV logs for game analytics
- **Report Generation**: Automatic TXT, PDF, and DOCX reports
- **Extensible Design**: Easy to add new loaders, commands, or states

---

## Build & Run Instructions

### Prerequisites
- **Java 11** or higher
- **Maven 3.6+**
- Internet connection (first build downloads dependencies)

### Installation

1. **Clone/Download the Project**
```bash
git clone <repository-url>
cd Alternative-jepordy-project
```

2. **Build the Project**
```bash
mvn clean compile
```

3. **Run Tests**
```bash
mvn test
```

4. **Run the Game**
```bash
mvn exec:java -Dexec.mainClass="com.project.App"
```

Or using Java directly:
```bash
mvn package
java -cp target/project-1.0.jar com.project.App
```

### Expected Output on Startup
```
Hello World!
Player 1: Alice, ID: 1
Player 2: Bob, ID: 2
Player 3: Carol, ID: 3
Player 4: Dave, ID: 4

Category: Variables & Data Types
Category: Control Structures
...

Welcome to jepordy!
These are the categories:
Variables & Data Types : 
    - $100
    - $200
    ...
```

---

## File Format Specifications

The game loads questions from three different file formats. All three must be present in the project root directory.

### 1. CSV Format (`sample_game_CSV.csv`)

**Structure:**
```csv
Category,Value,Question,OptionA,OptionB,OptionC,OptionD,CorrectAnswer
Variables & Data Types,100,Which of the following declares an integer variable in C++?,int num;,float num;,num int;,integer num;,A
Control Structures,200,What is the output of: if (5 > 10) cout << 'Hi'; else cout << 'Bye';,Hi,Bye,Error,Nothing,B
```

**Field Specifications:**
- **Category** (String): Question category name
- **Value** (Integer): Point value (100, 200, 300, 400, 500)
- **Question** (String): Question text
- **OptionA, OptionB, OptionC, OptionD** (String): Four answer choices
- **CorrectAnswer** (String): Single letter A, B, C, or D

**Rules:**
- First line must be header (will be skipped)
- All rows must have exactly 8 columns
- No blank lines or extra commas
- Categories with same name will be merged
- Special characters should be plain text (no HTML entities)

### 2. JSON Format (`sample_game_JSON.json`)

**Structure:**
```json
[
    {
        "Category": "Variables & Data Types",
        "Value": 100,
        "Question": "Which of the following declares an integer variable in C++?",
        "Options": {
            "A": "int num;",
            "B": "float num;",
            "C": "num int;",
            "D": "integer num;"
        },
        "CorrectAnswer": "A"
    }
]
```

**Field Specifications:**
- **Category** (String): Question category name
- **Value** (Number): Point value
- **Question** (String): Question text
- **Options** (Object): Keys A, B, C, D with string values
- **CorrectAnswer** (String): Single letter A, B, C, or D

**Rules:**
- Root element must be an array `[]`
- Each question is a JSON object
- Options must contain exactly 4 keys: A, B, C, D
- Must be valid JSON (use JSON validator)
- UTF-8 encoding

### 3. XML Format (`sample_game_XML.xml`)

**Structure:**
```xml
<?xml version='1.0' encoding='utf-8'?>
<JeopardyQuestions>
    <QuestionItem>
        <Category>Variables &amp; Data Types</Category>
        <Value>100</Value>
        <QuestionText>Which of the following declares an integer variable in C++?</QuestionText>
        <Options>
            <OptionA>int num;</OptionA>
            <OptionB>float num;</OptionB>
            <OptionC>num int;</OptionC>
            <OptionD>integer num;</OptionD>
        </Options>
        <CorrectAnswer>A</CorrectAnswer>
    </QuestionItem>
</JeopardyQuestions>
```

**Field Specifications:**
- **Category** (String): Question category, use HTML entities for special chars
- **Value** (Number): Point value
- **QuestionText** (String): Question text
- **Options** (Container): Contains OptionA, OptionB, OptionC, OptionD elements
- **CorrectAnswer** (String): Single letter A, B, C, or D

**Rules:**
- Root element must be `<JeopardyQuestions>`
- Each question wrapped in `<QuestionItem>`
- XML special characters must use entities:
  - `&` → `&amp;`
  - `<` → `&lt;`
  - `>` → `&gt;`
  - `"` → `&quot;`
  - `'` → `&apos;`
- Must be well-formed XML
- UTF-8 encoding required

### Creating Custom Question Files

**Best Practices:**
1. Start with one of the sample files as a template
2. Use consistent point values (100, 200, 300, 400, 500)
3. Keep categories short (< 25 characters)
4. Test with a few questions first
5. Ensure correct answers are accurate (A, B, C, or D only)
6. Avoid special characters in CSV (use JSON or XML instead)

**Common Errors:**
- ❌ Missing columns in CSV
- ❌ Invalid JSON structure (missing brackets, commas)
- ❌ Unescaped special characters in XML
- ❌ Incorrect answer letters (must be A, B, C, or D)
- ❌ Non-numeric values in Value field
- ❌ Empty option fields

---

## Architecture & Design Patterns



## Game Flow

### Startup Sequence
1. `App.main()` creates Game singleton
2. Logger is created and registered as observer
3. Game loads questions from CSV, JSON, XML files
4. Categories are merged and displayed
5. PlayTurn manages player setup

### Turn Sequence (State Pattern)
```
1. ChooseCategory → Player selects category
2. ChooseValue → Player selects point value
3. PresentQuestion → Question displayed
4. ChooseOption → Player selects A, B, C, or D
5. AcceptAnswer → Answer validated
6. UpdateScore → Score updated, turn logged
7. TurnEnded → Next player's turn
```

### Game Termination
1. Player types "quit" during category selection
2. Game generates reports (TXT, PDF, DOCX)
3. Final scores displayed
4. Logger stops recording events

---

## Output Files

After playing the game, the following files are generated in the project root:

### 1. `game_event_log.csv`
**Purpose:** Process mining event log  
**Format:** CSV with timestamp, activity, player info

**Structure:**
```csv
Case_ID,Player_ID,Activity,Timestamp,Category,Question_Value,Answer_Given,Result,Score_After_Play
a1b2c3d4,1,Enter Player Name,2025-11-26T20:15:30.123,,,Alice,,0
a1b2c3d4,1,Answer Question,2025-11-26T20:16:45.678,Science,200,Water,Correct,200
```

**Use Cases:**
- Process mining analysis (ProM, Disco, Celonis)
- Performance analytics
- Player behavior patterns
- Game flow optimization

### 2. `game_report.txt`
**Purpose:** Human-readable plain text report  
**Format:** Plain text with sections

**Contains:**
- Title and timestamp
- Final player scores
- Turn-by-turn breakdown
- Questions, answers, results

### 3. `game_report.pdf`
**Purpose:** Professional formatted report  
**Format:** PDF with layout and styling  
**Library:** Apache PDFBox 2.0.30

**Features:**
- Multiple pages (auto-paging)
- Bold headers, formatted text
- Tables for scores
- Professional layout

### 4. `game_report.docx`
**Purpose:** Editable Microsoft Word document  
**Format:** DOCX with tables  
**Library:** Apache POI 5.2.5

**Features:**
- Tables for scores and turns
- Bold/italic formatting
- Editable in Microsoft Word/LibreOffice
- Detailed turn information section

---



## Configuration & Dependencies

### Maven Dependencies (`pom.xml`)

```xml
<!-- JSON Processing -->
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.18.0</version>
</dependency>

<!-- XML Processing -->
<dependency>
    <groupId>com.fasterxml.jackson.dataformat</groupId>
    <artifactId>jackson-dataformat-xml</artifactId>
    <version>2.18.0</version>
</dependency>

<!-- PDF Generation -->
<dependency>
    <groupId>org.apache.pdfbox</groupId>
    <artifactId>pdfbox</artifactId>
    <version>2.0.30</version>
</dependency>

<!-- DOCX Generation -->
<dependency>
    <groupId>org.apache.poi</groupId>
    <artifactId>poi-ooxml</artifactId>
    <version>5.2.5</version>
</dependency>

<!-- Testing -->
<dependency>
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>4.11</version>
    <scope>test</scope>
</dependency>
```
