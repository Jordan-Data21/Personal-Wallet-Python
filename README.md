# Personal-Wallet-Python
Personal Finance Manager developed in Python, featuring data persistence via .txt files, exception handling, and interactive CRUD operations
# 💰 Personal Wallet System (Python)

A robust command-line application designed to help users track their daily expenses, categorize spending, and maintain a persistent financial record.

## 🚀 Core Features
- **Expense Logging:** Register names, amounts, and categories with automatic text formatting.
- **Data Persistence:** All records are saved to and loaded from a `Billetera_personal.txt` file.
- **Input Validation:** Prevents crashes by handling empty lines and ensuring numeric inputs are valid.
- **Search & Destroy:** Efficiently find specific expenses or remove records by name.
- **Summary Reports:** Real-time calculation of total monthly spending.

## 🛠️ Technical Stack
- **Language:** Python 3.x
- **Data Structures:** Lists of Dictionaries (JSON-like structure).
- **File I/O:** Reading and writing operations with automated cleanup.
- **Logic:** Complex conditional flows and iterative search algorithms.

## 🧠 Key Learnings
During development, I focused on **Data Integrity**. I implemented a safety filter (`if len(parts) == 3`) to handle "phantom lines" in text files, which prevented common `IndexError` crashes. This project helped me master the balance between **Program Flow**, **System State**, and **User Decisions**.
