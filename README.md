# Trendyol Test Automation Project (JUnit)

This project is a test automation suite developed using the JUnit framework to test the core functionalities of the Trendyol e-commerce platform.

## 🛠 Technologies & Tools
* **Language:** Java
* **Test Framework:** JUnit 5
* **Automation Tool:** Selenium WebDriver
* **Build Tool:** Maven

## 📋 Project Rules

### Writing Rules
* **Comments:** Meaningful comment lines must be included within the code blocks for clarity.

### Naming Conventions
1. All names must end with their respective **type**.
   * e.g., `courseManagerButton`, `loginEmailText`, `categoryDropdown`.
2. **camelCase** must be used for all variable and method names.
3. Type-based naming applies to all UI elements (button, text, dropdown, etc.).

---

## 🚀 Git & GitHub Workflow

### GitHub DOs
* **Branching:** The first step after being added as a collaborator is to create a new branch.
* **Adding Files:** Do not use `git add .` blindly. Use the specific file path instead.
   * *Example:* `git add src/test/java/tests/QA_Suleyman/US_10.java`
   * (Tip: Right-click the class > Copy Path > Path from Content Root).
* **Syncing:** Always run `git pull` on the **main** branch before starting work.
* **Merging:** Perform `git pull` on **main**, then switch to your branch and **merge** the changes.
* **Status Check:** Continuously verify that you are working on your branch and NOT on the main branch.
* **Commit Messages:** Use the format `-m "date name"` when committing.

### GitHub DON'Ts
* **Main Branch:** Never work directly on the **main** branch.
* **Pushing:** Do not push changes without prior communication.
* **Shared Areas:** If a change is needed in a shared part of the project, contact the **Lead** first.

---

## 🛠 Installation and Execution

1. Clone the repository:
   ```bash
   git clone [https://github.com/KaracaSuleyman/Trendyol_Junit.git](https://github.com/KaracaSuleyman/Trendyol_Junit.git)
