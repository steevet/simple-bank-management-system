# Simple Bank Management System

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Interface](https://img.shields.io/badge/Interface-CLI-555555?style=flat-square)
![Dependencies](https://img.shields.io/badge/Dependencies-Java%20Standard%20Library-blue?style=flat-square)

A command-line banking simulation written in Java. The application manages multiple customer accounts in memory and provides a menu-driven interface for viewing account details, searching for accounts, depositing funds and withdrawing funds.

This project demonstrates object-oriented programming, encapsulation, arrays, linear search, conditional logic and interactive console input.

## Features

- Initialize multiple customer accounts at application startup.
- Record account numbers, account holder names, account types and opening balances.
- Display all registered accounts or search for a specific account number.
- Deposit funds into an existing account.
- Withdraw funds with an insufficient-balance check.
- Report unsuccessful account searches.
- Navigate a menu until the user chooses to exit.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Java | Application and business logic |
| `java.util.Scanner` | Console input |
| Java arrays | In-memory account storage |
| Java CLI | User interface |

No external libraries, database or build framework are required.

## Application Architecture

The application consists of two classes in the `bank2` package. The entry point manages the console menu and account collection, while `BankDetails` encapsulates individual account data and operations.

```mermaid
flowchart TD
    U[Console user] --> M[Bank_Management]
    M --> A[BankDetails array]
    A --> B[BankDetails instances]
    B --> C[Account details and balance]
    B --> D[Deposit and withdrawal methods]
    M --> S[Linear account search]
    S --> A
```

### Core Classes

| Class | Responsibility |
| --- | --- |
| `Bank_Management` | Initializes accounts, displays the menu, locates accounts and dispatches operations. |
| `BankDetails` | Stores account information and implements account-level operations. |

### Core Methods

| Method | Description |
| --- | --- |
| `openAccount()` | Reads account number, type, name and opening balance from the console. |
| `showAccount()` | Prints account details and current balance. |
| `deposit()` | Reads an amount and adds it to the balance. |
| `withdrawal()` | Subtracts an amount when the current balance is sufficient; otherwise reports failure. |
| `search(String ac_no)` | Compares account numbers, displays matching details and returns whether a match was found. |
| `main(String[] arg)` | Initializes the application and executes the menu loop. |

## Project Structure

```text
simple-bank-management-system/
├── Bank_Management.java    # Entry point and BankDetails class
└── README.md               # Project documentation
```

## Getting Started

### Prerequisites

- Java Development Kit (JDK)
- A terminal or Java IDE

### Installation and Execution

```bash
git clone https://github.com/steevet/simple-bank-management-system.git
cd simple-bank-management-system
javac -d out Bank_Management.java
java -cp out bank2.Bank_Management
```

The `-d out` option places compiled classes in the correct package directory. Run the application interactively, entering each value when prompted, rather than redirecting a complete input file into it.

## Usage

1. Enter the number of customers to initialize.
2. Enter each customer's account number, account type, single-word name and opening balance.
3. Select an option from the banking menu.
4. For deposits, withdrawals and searches, enter the target account number.
5. Select option `5` to exit.

### Console Menu

```text
***Banking System Application***
1. Display all account details
2. Search by Account number
3. Deposit the amount
4. Withdraw the amount
5. Exit
```

### Example Scenario

The following is an illustrative scenario using fictional account data, not a captured execution transcript.

| Operation | Amount | Expected Balance |
| --- | ---: | ---: |
| Initialize account 1001 | $500 | $500 |
| Deposit | $200 | $700 |
| Withdraw | $100 | $600 |
| Attempt withdrawal (insufficient funds) | $1,000 | $600 |

## Engineering Concepts

- **Encapsulation:** Account fields are private and manipulated through account methods.
- **Object-oriented programming:** Each customer account is represented by a separate `BankDetails` instance.
- **Data structures:** An array holds the customer accounts for the duration of the session.
- **Control flow:** A `do-while` loop and `switch` statement drive the menu.
- **Searching:** Account lookup uses a linear search, with O(n) worst-case time complexity and O(1) auxiliary space. Storing n accounts requires O(n) space.
- **Business logic:** Withdrawal operations compare the requested amount against the current balance.

## Testing and Limitations

The source compiles with `javac`. No automated tests are included. A scripted input smoke test exposed an input-handling issue: multiple `Scanner` instances read from `System.in`, which can cause buffered input to be consumed by another scanner. End-to-end functionality has not been verified.

Suggested manual test cases after correcting the input handling:

| Test | Expected behavior |
| --- | --- |
| Search an existing account | Matching account details appear |
| Search an unknown account | Account-not-found message appears |
| Deposit a positive amount | Balance increases |
| Withdraw within available funds | Balance decreases |
| Withdraw more than available funds | Transaction is rejected |
| Exit | Application terminates |

The current implementation stores data only in memory. All accounts are lost when the program exits. Account balances use whole-number `long` values, and account holder names are read as single tokens. The application does not enforce positive transaction amounts, unique account numbers or authentication. It is an educational simulation, not a production banking system.

## Future Improvements

- Use a single shared input scanner and validate malformed input.
- Reject negative amounts, invalid opening balances and duplicate account numbers.
- Support full account holder names and dynamic account creation.
- Use integer minor units or `BigDecimal` for precise currency representation.
- Replace linear account searches with a `HashMap` for average O(1) lookup.
- Separate console input/output from account business logic.
- Add transaction history and account-to-account transfers.
- Add persistent storage with SQLite or PostgreSQL.
- Introduce JUnit tests and automated build checks with GitHub Actions.

## Author

[Steeve Toussaint](https://github.com/steevet)
