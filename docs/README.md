# COBOL Account Management System Documentation

## Overview

This documentation covers the COBOL-based student account management system. The system handles account balance inquiries, credit operations, and debit operations with built-in validation and balance tracking.

---

## COBOL Files Documentation

### 1. **main.cob** - MainProgram
**Purpose:** Entry point for the account management system providing a menu-driven interface.

**Key Functions:**
- Display main menu with operation options
- Accept user input and validate choices
- Orchestrate calls to the Operations module based on user selection
- Control program flow until user exits

**Operations Available:**
1. **View Balance (Option 1)** - Retrieves and displays current account balance
2. **Credit Account (Option 2)** - Adds funds to the account
3. **Debit Account (Option 3)** - Withdraws funds from the account with validation
4. **Exit (Option 4)** - Terminates the program

**Key Business Rules:**
- Operates in a loop until user selects exit (Option 4)
- Menu is repeated after each operation for continuous transaction processing
- Invalid choices (not 1-4) trigger an error message and redisplay the menu
- Program terminates gracefully with a goodbye message

**Data Structure:**
- `USER-CHOICE`: Numeric field (PIC 9) for menu selection
- `CONTINUE-FLAG`: Text flag ('YES'/'NO') controlling the main loop

---

### 2. **data.cob** - DataProgram
**Purpose:** Persistent data storage and retrieval module for student account balances.

**Key Functions:**
- Manages in-memory balance storage for the student account
- Performs READ operations to retrieve current balance
- Performs WRITE operations to update balance after transactions
- Acts as the single source of truth for account data

**Operations:**
- **READ**: Retrieves the current stored balance from `STORAGE-BALANCE`
- **WRITE**: Updates `STORAGE-BALANCE` with a new balance value

**Key Business Rules:**
- Initial account balance is set to **1000.00** (currency units)
- Balance is stored with two decimal places (PIC 9(6)V99 format)
- All balance updates must go through this module to maintain consistency
- Data is passed via the LINKAGE SECTION for inter-program communication

**Data Structure:**
- `STORAGE-BALANCE`: Primary balance storage (Initial: 1000.00)
- `OPERATION-TYPE`: Specifies READ or WRITE operation
- `PASSED-OPERATION`: Receives operation type from calling program
- `BALANCE`: Linkage field for balance exchange

---

### 3. **operations.cob** - Operations
**Purpose:** Business logic module handling credit and debit transactions with validation.

**Key Functions:**
- Display current account balance (TOTAL operation)
- Process credit transactions (CREDIT operation)
- Process debit transactions (DEBIT operation) with insufficient funds validation
- Manage transaction flow and balance updates

**Operations:**

#### **TOTAL (View Balance)**
- Calls DataProgram to READ current balance
- Displays balance to user
- No balance modification

#### **CREDIT (Add Funds)**
- Prompts user to enter credit amount
- Retrieves current balance from DataProgram
- Adds credit amount to balance
- Updates balance in DataProgram
- Displays new balance to user
- No validation restrictions on credit amount

#### **DEBIT (Withdraw Funds)**
- Prompts user to enter debit amount
- Retrieves current balance from DataProgram
- **Validates** that account has sufficient funds (balance ≥ amount)
- If sufficient: Deducts amount and updates balance, displays new balance
- If insufficient: Displays error message, balance remains unchanged

**Key Business Rules:**
- **Initial Balance**: 1000.00 for all student accounts
- **Credit Transactions**: Unlimited; always succeed
- **Debit Transactions**: Subject to insufficient funds check
  - User cannot withdraw more than current balance
  - Transaction is rejected if funds are insufficient
  - Original balance is preserved on failed debit
- All balance values use two decimal places (currency format)
- Current balance is always retrieved before transaction to ensure accuracy

**Data Structure:**
- `OPERATION-TYPE`: Specifies operation (TOTAL/CREDIT/DEBIT)
- `AMOUNT`: User-entered transaction amount
- `FINAL-BALANCE`: Current balance for transaction calculations
- `PASSED-OPERATION`: Receives operation type from calling program

---

## Program Flow

```
MainProgram (main.cob)
    │
    ├─→ Display Menu
    ├─→ Accept User Choice
    └─→ EVALUATE Choice
         │
         ├─ Choice 1: Call Operations 'TOTAL'
         │             └→ Operations retrieves & displays balance
         │
         ├─ Choice 2: Call Operations 'CREDIT'
         │             └→ Operations accepts amount
         │             └→ Updates balance via DataProgram
         │
         ├─ Choice 3: Call Operations 'DEBIT'
         │             └→ Operations accepts amount
         │             └→ Validates sufficient funds
         │             └→ Updates balance if valid
         │
         └─ Choice 4: Exit Program
                      └→ Set CONTINUE-FLAG = 'NO'
```

---

## Student Account Specifications

### Starting Balance
- All student accounts begin with a balance of **1000.00** (currency units)

### Account Operations

| Operation | Type | Validation | Side Effects |
|-----------|------|-----------|--------------|
| View Balance | Query | None | None |
| Credit (Deposit) | Update | None | Increases balance by amount |
| Debit (Withdrawal) | Update | Balance ≥ Amount | Decreases balance only if sufficient funds |

### Business Constraints
1. **No Negative Balances**: Debit operations are rejected if they would result in a negative balance
2. **Two Decimal Precision**: All amounts are stored with cents (XX.XX format)
3. **Persistent Storage**: Balance persists across operations within a session via DataProgram
4. **Sequential Access**: Only one operation can be processed at a time (menu-driven)

---

## Technical Notes

### Data Types
- **Numeric Fields**: `PIC 9(6)V99` - supports values from 0 to 999999.99
- **Operation Codes**: `PIC X(6)` - 6-character text strings
- **User Input**: Menu choice is `PIC 9` (single digit)

### Inter-Program Communication
- Programs communicate via CALL statements with USING parameters
- LINKAGE SECTION defines shared data between programs
- Each called program returns via GOBACK statement

### Error Handling
- Menu validates user input; invalid choices display error message
- Debit operations validate balance before processing
- Debit failures display appropriate error message without modifying balance

---

## Usage Example

```
1. User runs MainProgram
2. Menu displays with 4 options
3. User enters "1" to view balance
   - System displays: "Current balance: 1000.00"
4. User enters "2" to credit account
   - System prompts: "Enter credit amount:"
   - User enters: 500
   - System displays: "Amount credited. New balance: 1500.00"
5. User enters "3" to debit account
   - System prompts: "Enter debit amount:"
   - User enters: 2000
   - System displays: "Insufficient funds for this debit." (Balance remains 1500.00)
6. User enters "3" to debit again
   - User enters: 500
   - System displays: "Amount debited. New balance: 1000.00"
7. User enters "4" to exit
   - System displays: "Exiting the program. Goodbye!"
   - Program terminates
```

---

## Maintenance Notes

### Common Modifications
- To change initial balance: Modify `STORAGE-BALANCE` VALUE in data.cob
- To add new operations: Extend EVALUATE statement in operations.cob and add logic
- To add account validation: Insert checks in operations.cob DEBIT section
- To persist data to file: Modify DataProgram to use FILE-SECTION instead of WORKING-STORAGE

### Future Enhancements
- Multi-account support (account ID parameter)
- File-based persistent storage
- Transaction history logging
- Interest calculations
- Overdraft protection options
- Multiple user authentication

---

## Sequence Diagram - Application Data Flow

The following diagram illustrates the complete data flow and interactions between the three COBOL programs for each type of transaction:

```mermaid
sequenceDiagram
    actor User
    participant Main as MainProgram<br/>(main.cob)
    participant Ops as Operations<br/>(operations.cob)
    participant Data as DataProgram<br/>(data.cob)
    participant Storage as STORAGE-BALANCE<br/>(In-Memory)

    rect rgb(200, 220, 255)
        Note over Main: User Interaction Loop
        User->>Main: Run Program
        Main->>Main: Display Menu (Options 1-4)
        User->>Main: Select Option
    end

    alt Option 1: View Balance (TOTAL)
        rect rgb(240, 255, 240)
            Main->>Ops: CALL 'Operations' USING 'TOTAL'
            Ops->>Data: CALL 'DataProgram' USING 'READ'
            Data->>Storage: MOVE STORAGE-BALANCE TO BALANCE
            Data-->>Ops: RETURN Balance (1000.00)
            Ops-->>Main: Display "Current balance: 1000.00"
            Ops->>Ops: GOBACK
        end

    else Option 2: Credit Account (CREDIT)
        rect rgb(255, 250, 240)
            Main->>Ops: CALL 'Operations' USING 'CREDIT'
            Ops->>User: Prompt "Enter credit amount:"
            User->>Ops: Input Amount (e.g., 500)
            Ops->>Data: CALL 'DataProgram' USING 'READ'
            Data->>Storage: MOVE STORAGE-BALANCE TO BALANCE
            Data-->>Ops: RETURN Current Balance
            Ops->>Ops: ADD Amount TO FINAL-BALANCE
            Ops->>Data: CALL 'DataProgram' USING 'WRITE'
            Data->>Storage: MOVE New Balance TO STORAGE-BALANCE
            Data-->>Ops: RETURN (Balance Updated)
            Ops-->>Main: Display "Amount credited. New balance: 1500.00"
            Ops->>Ops: GOBACK
        end

    else Option 3: Debit Account (DEBIT)
        rect rgb(255, 240, 245)
            Main->>Ops: CALL 'Operations' USING 'DEBIT'
            Ops->>User: Prompt "Enter debit amount:"
            User->>Ops: Input Amount (e.g., 2000)
            Ops->>Data: CALL 'DataProgram' USING 'READ'
            Data->>Storage: MOVE STORAGE-BALANCE TO BALANCE
            Data-->>Ops: RETURN Current Balance (1000.00)
            
            alt Balance >= Amount?
                Note over Ops: Validation PASSED
                Ops->>Ops: SUBTRACT Amount FROM FINAL-BALANCE
                Ops->>Data: CALL 'DataProgram' USING 'WRITE'
                Data->>Storage: MOVE New Balance TO STORAGE-BALANCE
                Data-->>Ops: RETURN (Balance Updated)
                Ops-->>Main: Display "Amount debited. New balance: 500.00"
            else Insufficient Funds
                Note over Ops: Validation FAILED
                Ops-->>Main: Display "Insufficient funds for this debit."
                Note over Storage: Balance UNCHANGED
            end
            Ops->>Ops: GOBACK
        end

    else Option 4: Exit
        rect rgb(255, 200, 200)
            Main->>Main: MOVE 'NO' TO CONTINUE-FLAG
            Main->>Main: DISPLAY "Exiting the program. Goodbye!"
            Main->>Main: STOP RUN
        end
    end

    Note over Main,Storage: Sequence repeats from Menu Display until user exits
```

### Sequence Diagram Key Points

**Program Call Chain:**
- **MainProgram** → **Operations** → **DataProgram** → **STORAGE-BALANCE**
- Each program returns control via GOBACK statement

**Data Flow Patterns:**

1. **View Balance (READ-ONLY)**
   - MainProgram → Operations → DataProgram → Retrieve balance → Return to Operations → Display to user
   - No data modification; purely informational

2. **Credit Account (READ + WRITE)**
   - Retrieve current balance
   - Calculate new balance (ADD operation)
   - Write new balance back to storage
   - Display confirmation

3. **Debit Account (READ + CONDITIONAL WRITE)**
   - Retrieve current balance
   - **Validate** balance >= requested amount
   - If valid: Calculate new balance (SUBTRACT) and write
   - If invalid: Reject operation, balance remains unchanged
   - Display appropriate message

**Bi-directional Communication:**
- **Request**: Operation type and parameters flow from MainProgram → Operations → DataProgram
- **Response**: Data and results flow from DataProgram → Operations → MainProgram → User

**State Management:**
- Current balance stored in `STORAGE-BALANCE` (DataProgram)
- Persists across all operations within a session
- Single source of truth for account state
