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

1. Open [OneCompiler Java](https://onecompiler.com/java) and add all five source files (Transactable.java, BankAccount.java, SavingsAccount.java, CheckingAccount.java, and Main.java) as tabs in the workspace.
2. Open the *I/O* panel and enter each menu choice and input value on its own separate line in the *STDIN* box in the exact order prompted by the program.
3. Click *Run* to compile and execute the program, and view the results in the *OUTPUT* panel.

## System Explanation

The Banking and ATM System simulates banking and ATM transactions in runtime memory using an ArrayList<BankAccount>:

- *Initialization:* At startup, Main creates an ArrayList<BankAccount> and preloads sample SavingsAccount and CheckingAccount records so transactions can be tested immediately.
- *Main Menu & Account Creation:* Users can log into an existing ATM account, open a new Savings or Checking account, list all registered accounts, or exit the system.
- *Authentication:* Logging in verifies that the entered account number exists and allows up to 3 attempts to enter the matching 4-digit PIN.
- *ATM Session Operations:* Authenticated users can view their account summary, deposit funds, withdraw funds based on subclass rules (maintaining a minimum balance for SavingsAccount or staying within the overdraft limit for CheckingAccount), transfer funds to another valid account, change their PIN, apply interest on savings accounts, or end the session.
- *Input Validation:* The system catches non-numeric inputs (NumberFormatException), rejects out-of-range menu choices, blocks zero or negative transaction amounts, enforces 3–10 digit unique account numbers and 4-digit PINs, and prevents blank account holder names.

## Preloaded Sample Accounts

- **Account 1001** — Jay Cruz | Savings Account | PIN: 1234 | Balance: 5000.00 | Min Balance: 500.00 | Interest Rate: 2.00%
- **Account 1002** — Maya Santos | Checking Account | PIN: 4321 | Balance: 2500.00 | Overdraft Limit: 1000.00
- **Account 1003** — Leo Reyes | Savings Account | PIN: 1111 | Balance: 8000.00 | Min Balance: 500.00 | Interest Rate: 2.50%
