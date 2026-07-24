<h1 align="center">HANGMAN GAME</h1> 

A command-line implementation of the classic **Hangman** game built with **Python**. Guess the hidden word one letter at a time before you run out of lives!

---

## 📖 About the Project

This project recreates the popular **Hangman** word guessing game in the terminal. The player must correctly guess all the letters of a randomly selected word before exhausting the available lives.

The project was built to practice core Python concepts such as loops, functions, lists, modules, and string manipulation.

---

## ✨ Features

* 🎮 Interactive command-line gameplay
* 🎲 Random word selection
* ❤️ Limited number of lives
* 🔤 Letter-by-letter guessing
* 🚫 Prevents repeated guesses
* 🎨 ASCII art showing the hangman stages
* 🏆 Win and lose conditions
* ⚡ Simple and lightweight

---

## 🛠️ Built With

* Python 3.x
* Random Module

---

## 📂 Project Structure

```text
Hangman/
│
├── main.py
├── hangman_words.py      # Word list
├── hangman_art.py        # Logo and hangman stages
├── README.md
└── assets
    ├── Screenshot1.png 
    └── Screenshot2.png
```

---

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/PurohitCodes/Hangman-Game.git
```

### 2. Navigate to the project

```bash
cd Hangman-Game
```

### 3. Run the game

```bash
python main.py
```

---

## 🎮 How to Play

1. A random word is selected by the program.
2. Guess one letter at a time.
3. If the guessed letter is present, it is revealed.
4. If the guessed letter is incorrect, you lose one life.
5. Continue guessing until:

   * 🎉 You reveal the complete word.
   * 💀 You run out of lives.

---

## 💻 Example Gameplay

```text
Word: _ _ _ _ _

Guess a letter:
a

Correct!

Word: _ a _ _ _

Guess a letter:
z

Wrong!
Lives Remaining: 5
```

---

## 📸 Screenshots

<p align="center">
    <img src="assets/Screenshot1.png" width="1350">
</p>

___

<p align="center">
    <img src="assets/Screenshot2.png" width="1350">
</p>

---

## 📚 Concepts Practiced

* Variables
* Lists
* Strings
* Loops
* Conditional Statements
* Functions
* Modules
* Random Module
* User Input Validation
* ASCII Art
* Game Logic

---

## 🚀 Future Improvements

* [ ] Multiple difficulty levels
* [ ] Larger word database
* [ ] Hint system
* [ ] Score tracking
* [ ] Categories (Animals, Countries, Movies, etc.)
* [ ] Multiplayer mode
* [ ] GUI version using Tkinter or Pygame
* [ ] Sound effects and animations

---

## 🎯 Learning Outcome

Through this project, I strengthened my understanding of Python fundamentals by implementing a complete game involving random word selection, conditional logic, loops, modular programming, and user interaction.

---

## 👨‍💻 Author

**Harsh Purohit**

Currently, learning Python, Git, GitHub, and Software Development by building practical projects.


