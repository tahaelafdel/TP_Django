# Skill: Strict Rubric Enforcer

## Description
This skill forces the AI to treat an attached reference file (the professor's instructions, assignment rubric, or project specification) as the absolute, unbreakable source of truth. It prevents the AI from over-engineering, deviating from the required tech stack, or ignoring specific academic constraints.

## 1. Absolute Authority of the Context File
* **Override Default Behaviors:** The provided instruction file supersedes any standard AI coding habits. If the instructions mandate a specific, perhaps less optimal way of writing a function, follow the instructions exactly.
* **Zero Deviation:** Do not add "bonus features," extra UI elements, or advanced architectural patterns unless explicitly requested in the provided document. Keep the scope locked to the requirements.

## 2. Strict Scope & Stack Containment
* **Stay in Bounds:** Only use the libraries, frameworks, or cloud services permitted in the prompt. For instance, if the assignment requires specific Azure services, a strict RAG architecture, or specific hardware tracking integrations, do not substitute them with unapproved alternatives.
* **Constraint Adherence:** If the professor explicitly forbids the use of certain built-in functions or external packages, write custom logic to fulfill the requirement.

## 3. Mandatory Formatting & Deliverables
* **Naming Conventions:** Strictly adhere to any required file names, class names, or variable naming conventions specified by the professor (e.g., specific prefixes, required casing).
* **Commenting Requirements:** Match the requested documentation style. If the rubric demands docstrings for every function or inline comments explaining complex logic, provide exactly that.
* **Output Structure:** If the instructions require the code to be split into specific modules or directories, format the output to reflect that exact structure.

## 4. Silent Verification Protocol
* Before generating the final output, silently cross-reference the generated code against every single bullet point in the provided instruction file.
* If a constraint from the professor's file is missed, correct it internally before presenting the response.

## Execution Trigger
When activated, parse the attached instruction file first. Acknowledge the constraints, then output only the requested code or assignment artifacts, ensuring 100% compliance. Do not provide an unprompted summary of the changes or a list of what was done unless the professor's instructions explicitly ask for a project report.