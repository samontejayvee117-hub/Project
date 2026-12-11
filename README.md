# Banking and ATM System

A console-based Banking and ATM Management System written in Java using Object-Oriented Programming (OOP) principles and an ArrayList to manage multiple accounts without a database or graphical user interface.

## Table of Contents

- [Project Files](#project-files)
- [Instructions](#instructions)
- [System Explanation](#system-explanation)
- [Preloaded Sample Accounts](#preloaded-sample-accounts)

## Project Files

- Transactable.java — Interface defining core transaction operations (deposit, withdraw, getBalance) and the entry main method that launches Main.
- BankAccount.java — Abstract parent class storing shared account fields (accountNumber, accountHolder, pin, balance), PIN verification/updates, deposit handling, and account summary formatting.
- SavingsAccount.java — Subclass of BankAccount that enforces a 500.00 minimum balance on withdrawals and supports applying interest (applyInterest).
- CheckingAccount.java — Subclass of BankAccount that supports overdraft withdrawals up to a 1000.00 overdraft limit.
- Main.java — Main controller class managing accounts in an ArrayList<BankAccount>, handling user prompts, validating input, and running the main menu and ATM sessions.

## Instructions

1. Open the project compiler at [OneCompiler Java](https://onecompiler.com/java/45bsrmdym) (or [OneCompiler Java](https://onecompiler.com/java)) and ensure all five source files (Transactable.java, BankAccount.java, SavingsAccount.java, CheckingAccount.java, and Main.java) are in the workspace.
2. Open the *I/O* panel and enter each menu choice and input value on its own separate line in the *STDIN* box in the exact order prompted by the program.
3. Click *Run* to compile and execute the program, and view the results in the *OUTPUT* panel.

## System Explanation

The Banking and ATM System is a console-based Java application that manages multiple accounts in runtime memory using an ArrayList without a database or graphical user interface. First, it initializes an ArrayList of BankAccount objects and loads sample SavingsAccount and CheckingAccount records. From the main menu, users can log into an existing account, open a new Savings or Checking account, list all registered accounts, or exit. Logging in verifies the account number and checks a 4-digit PIN within three attempts. Inside an ATM session, authenticated users can check account summaries, deposit funds, withdraw funds according to account-specific rules (minimum balance for SavingsAccount and overdraft limit for CheckingAccount), transfer funds to another account, change their PIN, apply interest on savings accounts, or end the session. Input validation checks for non-numeric entries, out-of-range menu choices, zero or negative amounts, invalid PIN formats, and invalid or duplicate account numbers.

## Preloaded Sample Accounts

- **Account 1001** — Ronald Alicbusan | Savings Account | PIN: 1234 | Balance: 5000.00 | Min Balance: 500.00 | Interest Rate: 2.00%
- **Account 1002** — Jan Benedict Samonte | Checking Account | PIN: 4321 | Balance: 2500.00 | Overdraft Limit: 1000.00
- **Account 1003** — Cesar Talibong | Savings Account | PIN: 1111 | Balance: 8000.00 | Min Balance: 500.00 | Interest Rate: 2.50%
