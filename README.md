# 🧮 Android Calculator (Author: Patryk Chatys)

An Android mobile application written in **Java** using **Android Studio** and **Gradle (Kotlin DSL)**. The calculator supports both basic arithmetic and complex mathematical expressions with parentheses, exponentiation, and square roots, along with a dedicated calculation history screen.

| Main Screen | Complex Expressions | History View |
| :---: | :---: | :---: |
| ![Screenshot 1](https://github.com/Patrykus9371/Android_Studio_Project/assets/59690880/215058b1-f7df-41a0-ba4a-bdc5a8ed7437) | ![Screenshot 2](https://github.com/Patrykus9371/Android_Studio_Project/assets/59690880/db923ea2-f18b-4a4e-a9b4-ad26f8812228) | ![Screenshot 3](https://github.com/Patrykus9371/Android_Studio_Project/assets/59690880/506b4d97-6ac2-41ba-bb55-3bd91193b568) |

## 📱 Features & Interface Description

### 🖥️ Display Screen

* A large, clear display at the top of the interface showing the currently entered mathematical expression and the final calculation result.

### ⚙️ Functional Buttons

* `CE` – clears the last entered character or expression element (allows quick corrections without resetting the entire input).
* `^` – exponentiation.
* `√` – square root.

### ➕ Basic & Advanced Mathematical Operations

* `C` – clears the entire entered expression and resets the calculator state.
* `()` – parentheses for grouping operations and enforcing operator precedence.
* `%` – percentage calculations.
* `/` – division (with division-by-zero protection).
* `X` – multiplication.
* `-` – subtraction.
* `+` – addition.
* `=` – parses and evaluates the entire entered mathematical expression.

### 🔢 Numerical & Special Buttons

* `0–9` – digits from 0 to 9.
* `.` – decimal point (with number format validation).
* `+/-` – toggles the sign of the number between positive and negative values.

### 📜 Calculation History

* A dedicated screen (`HistoriaActivity`) where users can browse the list of previously executed operations and their results.

## 🧱 Tech Stack

* **Java, Android SDK** – primary programming language and target platform.
* **Gradle (Kotlin DSL)** – project configuration and build system (`build.gradle.kts`).
* **Reverse Polish Notation (RPN)** & **Shunting Yard Algorithm** – parsing and evaluating complex expressions while respecting operator precedence and parentheses.
* **Data Structures (`Stack`)** – used for infix-to-postfix conversion and result evaluation.

## 🏗️ Architecture & Calculation Flow

The calculation logic is cleanly separated from the user interface layer (Separation of Concerns), making the application easier to test and maintain:

* **`MainActivity`** – manages the main calculator screen, handles button click events, builds the expression string, and passes data for processing.
* **`PostfixConverter`** – converts expressions from infix notation (e.g., `(2 + 3) * 4`) into Reverse Polish Notation (`2 3 + 4 *`) while preserving order of operations.
* **`RPNCalculator`** – takes the postfix expression and evaluates the final mathematical result using a stack.
* **`HistoriaActivity`** – a separate activity responsible for displaying the saved calculation history.

## 🚀 Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/Patrykus9371/Android_Studio_Project.git
   ```

2. Open the root project folder in **Android Studio** and wait for **Gradle** synchronization to finish.
3. Run the application on an Android emulator or a physical device.

| ![Zrzut ekranu 1](https://github.com/Patrykus9371/Android_Studio_Project/assets/59690880/215058b1-f7df-41a0-ba4a-bdc5a8ed7437) | ![Zrzut ekranu 2](https://github.com/Patrykus9371/Android_Studio_Project/assets/59690880/db923ea2-f18b-4a4e-a9b4-ad26f8812228) |  ![Zrzut ekranu 2024-06-08 202500235645454545](https://github.com/Patrykus9371/Android_Studio_Project/assets/59690880/506b4d97-6ac2-41ba-bb55-3bd91193b568)|
|---|---|---|

