Welcome to the QuestionBank wiki!

## Project Vision
- Question Bank
- Functions like Moodle's quiz question bank
- Stores questions of different types and retrieves them
- Exports to some sort of file?
- Questions would be stored and sorted by tags
- Could have multiple-choice questions with multiple answers
- Could have short answer questions
- Could have picture upload questions
- Coding Language: using Java

## Initial design (business rules)
- factor pattern, façade pattern, chain of responsibility pattern
- database functionality -- query questions
    - could also implement an actual database; might be too complex
- question class is abstract -- subclass with multi-choice, short-answer, etc.
- question collection: LinkedList with separate lookup table
- ability to serialize out all questions and import only certain ones back in -- good for testing and maybe querying
Team Project must have test code