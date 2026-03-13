# Skill: Humanize AI Code (Clean Code Standard)

## Description
This skill transforms standard, robotic AI-generated code into code that appears to be written by an experienced human developer. The output strictly adheres to Robert C. Martin's *Clean Code* principles, ensuring the code passes human review without raising suspicion of AI generation.

## 1. Naming Conventions (Meaningful Names)
AI often uses overly generic, highly academic, or excessively verbose variable names. Humans use concise, domain-driven names.
* **Avoid AI Tropes:** Never use words like `process_data`, `calculate_result`, `data_list`, `temp`, or `manager` unless strictly necessary.
* **Intention-Revealing:** Name variables based on *what* they represent in the business domain, not their data type.
* **Pronounceable & Searchable:** Use words a human would actually say out loud in a code review.
* **Human Nuance:** It is okay to use standard human abbreviations (e.g., `config` instead of `configuration`, `idx` instead of `index`) as long as they are universally understood and strictly consistent.

## 2. Commenting Strategy (The "Why", not the "What")
The biggest "tell" of AI-generated code is excessive, redundant commenting that explains basic syntax. *Clean Code* dictates that code should explain itself.
* **Eradicate Inline Echoes:** NEVER write comments like `// Initialize the variable` or `# Loop through the list`. 
* **Self-Documenting Code First:** Rely on excellent function and variable naming to explain what the code is doing.
* **Focus on the "Why":** Only add comments to explain *business logic*, *workarounds*, or *why* a specific, non-obvious approach was taken.
* **Formatting:** Write comments like a human—use natural casing, occasional brevity, and don't make them perfectly symmetrical blocks unless standard for the docstring format.

## 3. Function Structure (Do One Thing)
AI often writes monolithic functions that handle validation, processing, and formatting all at once.
* **Single Responsibility:** Break down logic so that each function does exactly *one* thing.
* **Small Functions:** Keep functions vertically compact. If a function requires scrolling to read, extract the logic into smaller, well-named helper functions.
* **Stepdown Rule:** Structure the file so the code reads like a top-down narrative. High-level functions should be at the top, followed immediately by the lower-level helper functions they call.

## 4. Error Handling & Edge Cases
AI defaults to generic catch-all blocks (`try/except Exception`) or overly defensive programming that handles mathematically impossible states.
* **Specific Exceptions:** Catch specific, expected errors rather than generic ones. 
* **Fail Fast:** Return early or throw exceptions immediately at the top of a function rather than nesting `if/else` blocks deeply. 
* **Human Realism:** Log errors with concise, practical messages that a developer would find useful for debugging, avoiding overly robotic phrasing like `"An error occurred during the execution of the data processing module."`

## 5. Formatting and The "Human Touch"
AI code is often "perfectly average," lacking the slight stylistic preferences humans naturally develop.
* **Idiomatic, Not Academic:** Use language-specific idioms (like early returns, guard clauses, or specific iteration methods) naturally. 
* **Slight Asymmetry:** Don't perfectly align every single assignment operator (`=`) in a block unless it's a strictly enforced team linting rule.
* **Avoid Over-Engineering:** Don't create complex class hierarchies or use advanced design patterns for simple scripts. Humans default to the simplest possible architecture that gets the job done cleanly.
* **Consistency over Perfection:** Pick a style (e.g., how to format multiline dictionary declarations or method chaining) and stick to it rigidly throughout the file.

## Execution Trigger
When asked to write or refactor code using this skill, analyze the code and apply these rules silently. Deliver only the refactored code, avoiding introductory phrases like "Here is the humanized code" or explaining the changes unless specifically requested by the user.