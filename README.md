# Console Tic-Tac-Toe Game

A console-based Tic-Tac-Toe game where a human plays against the computer, built incrementally through modular use cases.

---

## Primary Learning Objective

Strengthen logical thinking, control flow, and modular programming by breaking a complete game into small, understandable use cases.

---

## Use Cases

### UC1: Display Empty Tic-Tac-Toe Board

**Goal:** Display an empty 3×3 Tic-Tac-Toe board on the console.

**Key Concepts:** 2D Array, Initialization Logic, Nested Loops, Console Output Formatting

**Key Requirements:**
- Create a 3×3 character array
- Initialize all cells with `-`
- Print the board clearly

```java
static char[][] board = new char[3][3];

static void initializeBoard() {
    for (int i = 0; i < 3; i++)
        for (int j = 0; j < 3; j++)
            board[i][j] = '-';
}

static void printBoard() {
    System.out.println("-------------");
    for (int i = 0; i < 3; i++) {
        System.out.print("| ");
        for (int j = 0; j < 3; j++)
            System.out.print(board[i][j] + " | ");
        System.out.println();
        System.out.println("-------------");
    }
}
```

---

### UC2: Toss to Decide First Player and Symbol

**Goal:** Randomly decide who plays first and assign symbols (X or O).

**Key Concepts:** Random Number Generation, Conditional Logic, Game State Variables

**Key Requirements:**
- Randomly decide who starts
- Assign symbols accordingly
- Store current player information

```java
static boolean isHumanTurn;
static char humanSymbol;
static char computerSymbol;

static void tossAndAssignSymbols() {
    Random random = new Random();
    isHumanTurn = random.nextBoolean();
    if (isHumanTurn) { humanSymbol = 'X'; computerSymbol = 'O'; }
    else             { humanSymbol = 'O'; computerSymbol = 'X'; }
}
```

---

### UC3: Accept User Slot Input (1–9)

**Goal:** Allow the user to enter a slot number between 1 and 9.

**Key Concepts:** User Input Handling, Method Creation, Separation of Concerns

**Key Requirements:**
- Read integer input
- Return the slot value

```java
static int getUserSlot() {
    Scanner scanner = new Scanner(System.in);
    System.out.print("Enter a slot number (1-9): ");
    return scanner.nextInt();
}
```

---

### UC4: Convert Slot Number (1–9) to Board Index (Row, Column)

**Goal:** Convert a user-entered slot number into row and column indices.

**Key Concepts:** Zero-based Indexing, Mathematical Mapping, Division and Modulo, Utility Methods

**Key Requirements:**
- Convert slot (1–9) to valid row and column indices (0–2)

```java
static int getRowFromSlot(int slot) {
    return (slot - 1) / 3;
}

static int getColFromSlot(int slot) {
    return (slot - 1) % 3;
}
```

**Slot-to-Index Mapping:**

| Slot | Row | Column |
|------|-----|--------|
| 1    | 0   | 0      |
| 2    | 0   | 1      |
| 3    | 0   | 2      |
| 4    | 1   | 0      |
| 5    | 1   | 1      |
| 6    | 1   | 2      |
| 7    | 2   | 0      |
| 8    | 2   | 1      |
| 9    | 2   | 2      |

---

### UC5: Validate User Move

**Goal:** Ensure the move is within bounds and the cell is empty.

**Key Concepts:** Conditional Logic, Boundary Checking, Defensive Programming

**Key Requirements:**
- Row and column must be in range 0–2
- Cell must be empty (`-`)

```java
static boolean isValidMove(int row, int col) {
    if (row < 0 || row > 2 || col < 0 || col > 2)
        return false;
    return board[row][col] == '-';
}
```

---

## Project Structure

```
TicTacToe.java
│
├── board[][]              → 3×3 game board
├── isHumanTurn            → tracks whose turn it is
├── humanSymbol            → X or O assigned to human
├── computerSymbol         → X or O assigned to computer
│
├── initializeBoard()      → UC1: fills board with '-'
├── printBoard()           → UC1: prints formatted board
├── tossAndAssignSymbols() → UC2: random toss + symbol assignment
├── displayTossResult()    → UC2: prints toss outcome
├── getUserSlot()          → UC3: reads slot input from user
├── getRowFromSlot()       → UC4: converts slot to row index
├── getColFromSlot()       → UC4: converts slot to column index
└── isValidMove()          → UC5: validates row/col and cell
```

---

## How to Run

```bash
javac TicTacToe.java
java TicTacToe
```

**Requirements:** Java 8 or above
