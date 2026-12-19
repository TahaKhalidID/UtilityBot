# UtilityBot

A C++ console program that puts everyday tools behind one chat-style prompt. Type a command by name or number, and it asks for whatever it needs.

| Menu and greetings | Password tools |
|---|---|
| ![The help menu and three random greetings](screenshots/menu.png) | ![A generated password and a strength check](screenshots/password.png) |

| Tic-tac-toe | To-do list |
|---|---|
| ![A finished game of tic-tac-toe](screenshots/tic-tac-toe.png) | ![Adding, listing and removing a task](screenshots/todo.png) |

## Commands

| No. | Command | What it does |
|---|---|---|
| 0 | `help` | Shows the list of commands |
| 1 | `hello` | Replies with a random greeting |
| 2 | `calculator` | Basic math, BMI, age, tip and factorial |
| 3 | `converter` | Currency (USD, EUR, GBP, PKR, INR, JPY, CNY), Celsius and Fahrenheit, meters and feet |
| 4 | `clock` | Current time, countdown timer and stopwatch |
| 5 | `password` | Makes a random password of 8 to 50 characters, or scores yours out of 5 with tips |
| 6 | `random` | Random number in a range, coin flip and dice roll |
| 7 | `games` | Guess the number (1 to 100) and tic-tac-toe against the computer |
| 8 | `todo` | Add, list and remove tasks |
| 9 | `bye` | Closes the program |

Commands work in capital or small letters.

## Build and run

You need Windows and a C++ compiler such as g++ (MinGW) or Dev-C++. There is nothing else to install: the program is one file and uses only the standard library.

In PowerShell:

```powershell
git clone https://github.com/TahaKhalidID/UtilityBot.git
cd UtilityBot
cd Taha*
g++ UtilityBot.cpp -o UtilityBot.exe
./UtilityBot.exe
```

In Dev-C++, open `UtilityBot.cpp` and choose Compile & Run.

## Files

The code and the project documents are together in one folder. The pictures above are in `screenshots`.

| File | What it is |
|---|---|
| `UtilityBot.cpp` | The whole program |
| `UtilityBot Demo.mp4` | Video of the program running (194 MB, stored with Git LFS) |
| `UtilityBot Write-Up.docx` | Project report |
| `UtilityBot.pptx` | Presentation slides |

## Good to know

- Currency rates are fixed in the code, so they are not today's rates.
- The to-do list holds 10 tasks and is cleared when the program closes.
- Factorials are correct up to 12.

## About

Group project for the Programming Fundamentals course. Released under the [MIT License](LICENSE).
