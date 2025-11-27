# Test Suite Documentation
This Java project contains comprehensive unit tests for a Jeopardy-style game application. Below is an overview of each test suite and its purpose.
Test Suites Overview
# 1. AppTest.java
Basic placeholder test that verifies the testing framework is working correctly.

Single sanity check test

# 2. CSVGameLoaderTest.java (12 tests)
Tests the CSV file loader for game questions.
Key Test Cases:

✓ Loading valid CSV files with multiple categories
✓ Handling whitespace in CSV data
✓ Processing empty CSV files
✓ Handling insufficient columns (malformed rows)
✓ Non-existent file handling
✓ Invalid value parsing (non-numeric values)
✓ Multiple questions with same category grouping
✓ Empty field handling

# Example Test Result:
java// Tests that questions are properly grouped by category
testLoadCSVMultipleCategoriesSameName()
Expected: 1 category with 2 questions
Actual: ✓ Passed

# 3. CategoryTest.java (6 tests)
Tests the Category class functionality.
Key Test Cases:

✓ Adding questions successfully
✓ Rejecting already-used questions
✓ Finding questions by value
✓ Returning null for used questions
✓ Case-insensitive category name matching
✓ Null handling in equality checks

# 4. DocxReportStrategyTest.java (7 tests)
Tests DOCX report generation (currently a placeholder implementation).
Key Test Cases:

✓ File creation
✓ Player scores in output
✓ Turn details in output
✓ Table formatting
✓ Placeholder message printing
✓ Empty data handling

Note: Creates .docx.txt files as placeholders until Apache POI library is integrated.

# 5. GameLoaderFactoryTest.java (9 tests)
Tests the factory pattern for creating appropriate game loaders.
Key Test Cases:

✓ CSV loader instantiation
✓ JSON loader instantiation
✓ XML loader instantiation
✓ Case-insensitive file extension handling
✓ Path handling (Unix and Windows styles)
✓ Exception throwing for unsupported formats
✓ Exception throwing for missing extensions

# 6. GameboardTest.java (4 tests)
Tests the main game board functionality.
Key Test Cases:

✓ Adding categories
✓ Retrieving questions by category and value
✓ Invalid category handling
✓ Flagging questions as used

# 7. JSONGameLoaderTest.java (9 tests)
Tests JSON file loading for game questions.
Key Test Cases:

✓ Valid JSON parsing
✓ Whitespace handling
✓ Empty JSON arrays
✓ Non-existent files
✓ Malformed JSON handling
✓ Missing fields handling
✓ Multiple questions per category
✓ Nested quotes in strings

# 8. OptionsTest.java (1 test)
Simple test verifying Options (answer choices) creation.
9. PDFReportStrategyTest.java (7 tests)
Tests PDF report generation (placeholder implementation).
Key Test Cases:

✓ File creation with .pdf.txt extension
✓ Player scores inclusion
✓ Turn details inclusion
✓ Placeholder message output
✓ Empty players handling
✓ Empty turns handling

# 10. PlayTurnTest.java (4 tests)
Tests game turn mechanics and player management.
Key Test Cases:

✓ Adding valid number of players
✓ Input validation (rejecting invalid player counts)
✓ Player switching/rotation
✓ Quit game functionality

# 11. PlayerTest.java (7 tests)
Tests Player class functionality.
Key Test Cases:

✓ Unique player ID assignment
✓ Player name storage
✓ Initial score (0)
✓ Positive score updates
✓ Negative score updates
✓ Score independence between players

# 12. QuestionTest.java (2 tests)
Tests Questions class creation and state management.
Key Test Cases:

✓ Question object creation with all properties
✓ Marking questions as used

# 13. TxtReportStrategyTest.java (8 tests)
Tests text file report generation (fully implemented).
Key Test Cases:

✓ File creation
✓ Player scores formatting
✓ Turn details formatting
✓ Proper section headers ("FINAL SCORES", "TURN-BY-TURN RUNDOWN")
✓ Table headers
✓ Empty data handling
✓ Success message printing

# 14. XMLGameLoaderTest.java (9 tests)
Tests XML file loading for game questions.
Key Test Cases:

✓ Valid XML parsing
✓ Whitespace trimming
✓ Empty XML handling
✓ Non-existent files
✓ Malformed XML handling
✓ Missing tags handling
✓ Category grouping
✓ Invalid value handling

# Test Coverage Summary
Total Test Count: ~80+ tests across 14 test classes
Key Patterns Used:

JUnit 4 framework with @Before, @After, @Test annotations
Temporary file creation for file I/O tests
Input/output stream capture for console testing
Comprehensive edge case coverage (empty data, malformed input, etc.)

Testing Approaches:

Positive Testing: Verifying expected behavior with valid inputs
Negative Testing: Handling invalid inputs, missing files, malformed data
Boundary Testing: Empty collections, null values
Integration Testing: Multiple components working together (loaders + categories + questions)

All tests follow best practices with proper setup/teardown, isolated test cases, and clear assertions.






<img width="587" height="464" alt="image" src="https://github.com/user-attachments/assets/ffe1320e-8487-4ea6-a6c5-5c14b6ab3639" />
