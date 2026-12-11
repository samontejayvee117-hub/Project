# Banking and ATM System

A console-based Banking and ATM Management System written in Java using Object-Oriented Programming (OOP) principles and an ArrayList to manage multiple accounts without a database or graphical user interface.

## Table of Contents

- [Instructions](#instructions)
- [System Explanation](#system-explanation)

## Instructions

1. Place all Java source files (Transactable.java, BankAccount.java, SavingsAccount.java, CheckingAccount.java, and BankingAtmSystem.java or Main.java) into OneCompiler's Java workspace.
2. Open the *I/O* panel and enter each menu choice and input value on its own separate line in the *STDIN* box in the order the program prompts for them.
3. Click *Run* to compile and execute the program, and view the output in the *OUTPUT* area.

## System Explanation

The Banking and ATM System simulates core banking and ATM operations in runtime memory using an ArrayList<BankAccount>:

- *Startup & Preloaded Accounts:* When the program launches, it creates an ArrayList of BankAccount objects and preloads sample SavingsAccount (1001, 1003) and CheckingAccount (1002) records for immediate testing.
- *Main Menu & Account Creation:* Users can log into an existing ATM account, open a new Savings or Checking account, view a directory of all registered accounts, or exit the system.
- *Authentication:* Logging in checks whether the entered account number exists and gives up to three attempts to enter the matching 4-digit PIN.
- *ATM Session Operations:* Authenticated users can view their account summary, deposit funds, withdraw funds based on account-specific rules (maintaining a minimum balance for SavingsAccount and respecting the overdraft limit for CheckingAccount), transfer funds to another valid account, change their PIN, apply interest on savings accounts, or exit the session.
- *Input Validation:* The system validates all user entries by catching non-numeric inputs, rejecting out-of-range menu choices, blocking zero or negative amounts, enforcing 4-digit PIN formats, and preventing duplicate or non-existent account numbers.
