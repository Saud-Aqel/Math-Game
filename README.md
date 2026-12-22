# 🧮 Math Game (C++)

## 📖 Overview

This project — **Math Game** — is an interactive C++ console quiz application that generates randomized arithmetic challenges based on user-selected difficulty levels and operation types.  

It tracks player answers in real time, provides immediate visual and audio feedback, and summarizes final quiz performance with a **PASS / FAIL** result.

---

## 🎯 Learning Purpose

This project was built to practice problem decomposition and clean procedural design in C++ (inspired by **Dr. Abu Hadhoud** at [ProgrammingAdvices.com](https://www.programmingadvices.com)).

Key concepts practiced:
- Structuring quiz state and question data with `struct` (`stQuestion`, `stQuizz`) and `enum` (`enQuestionsLevel`, `enOperationType`).
- Generating randomized numbers and mixed operations with `rand()` and `srand()`.
- Separating generation, user input, evaluation, and reporting into focused functions.
- Enhancing console UX with dynamic screen colors and audio alerts.

---

## ⚙️ Game Options & Flow

Before starting a quiz, the player configures three settings:

| Setting | Available Options |
|--------|-------------------|
| **Number of Questions** | `2` to `10` questions |
| **Question Level** | `[1] Easy (1–10)`, `[2] Med (10–50)`, `[3] Hard (50–100)`, `[4] Mix` |
| **Operation Type** | `[1] Add (+)`, `[2] Sub (-)`, `[3] Mul (x)`, `[4] Div (/)`, `[5] Mix` |

---

## ✨ Key Features

- **Dynamic Question Generation:** Supports fixed or mixed difficulty levels and arithmetic operations, including safe division-by-zero handling.
- **Instant Feedback:**
  - ✅ **Correct Answer:** Turns the console screen **Green** and increments the right-answer counter.
  - ❌ **Wrong Answer:** Turns the console screen **Red**, plays an alert sound (`\a`), and displays the correct answer.
- **Final Results Summary:** Displays `PASS` or `Fail` along with total questions, selected level, operation type, right answers, and wrong answers.
- **Replay Loop:** Prompts the player to play another quiz with a clean reset screen.

---

## 🔧 Technologies

- 💻 **C++ (Procedural / Functional Programming)**
- 🎲 Standard Randomization (`<cstdlib>`, `<ctime>`)
- 🧩 `struct` & `enum` for quiz modeling
- 🎨 Windows Console Color & Audio Feedback (`system("color ...")`, `\a`)

---

## 🏗️ Project Structure

```text
📂 Math-Game
┣ 📄 Math-Game.cpp
┣ 📄 Math-Game.slnx
┣ 📄 Math-Game.vcxproj
┣ 📄 Math-Game.vcxproj.filters
┗ 📄 README.md
```

---

## 💻 GitHub Repository
🔗 [github.com/Saud-Aqel/Math-Game](https://github.com/Saud-Aqel/Math-Game)
