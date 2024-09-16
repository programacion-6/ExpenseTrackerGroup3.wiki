## **1. Branch Naming Convention**

Branches should follow a clear structure that indicates the type of work being done and links it to a specific Trello card or task. Use the following format:

```
<type>/<trello-card-number>/<description>
```

- **`<type>`**: The branch type. The allowed types are:
    - **`feature`**: For developing new features or functionality.
    - **`bugfix`**: For fixing existing bugs or issues in the code.
    - **`hotfix`**: For urgent fixes that need to be applied quickly, often to production.
    - **`test`**: For adding, updating, or modifying unit or integration tests.
- **`<trello-card-number>`**: The Trello card number or identifier for the specific task. This links the branch directly to the task, ensuring traceability.
- **`<description>`**: A brief description in **kebab-case** (lowercase words separated by hyphens) indicating what the branch will address.

---

## **2. Commit Naming Convention**

Commits should be consistent and clear, following this format to ensure every change is well-documented:

```
<type>: <short-description>
```

- **`<type>`**: The type of commit. The allowed commit types are:
    - **`feat`**: For adding a new feature or functionality.
    - **`fix`**: For fixing a bug or issue.
    - **`refactor`**: For code restructuring or improvements without changing the functionality.
    - **`chore`**: For minor tasks or updates that don’t affect the code logic (e.g., updating dependencies).
    - **`docs`**: For adding or updating documentation about project.  
    - **`test`**: For adding, fixing, or improving tests.
    - **`build`**: For adding or modifing tools and dependencies for the project
- **`<short-description>`**: A brief description of what the commit does, preferably in the present tense. It should be clear and concise, not exceeding 72 characters.

## **3. Git flow**
![image](https://github.com/user-attachments/assets/d87aa51e-c4d2-4a45-9448-d63582f74265)
