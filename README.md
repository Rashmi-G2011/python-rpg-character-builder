# 🛡️ Python RPG Character Builder

This project is part of my Python learning journey through the freeCodeCamp Scientific Computing with Python certification. It simulates a simple RPG character creation system by validating user inputs and generating a formatted character sheet.

## 📌 Features

- Creates an RPG character using a custom function.
- Validates the character's name before creating the character.
- Ensures all character stats are valid integers.
- Checks that each stat is within the allowed range (1–4).
- Confirms that the total stat points equal 7.
- Displays the character's stats using visual indicators (● and ○).
- Returns clear error messages whenever invalid input is provided.

## 💻 Technologies Used

- Python 3

## 🧠 Code Explanation

- Defined a function named `create_character()` that accepts the character's name, strength, intelligence, and charisma.
- Validated the character name by checking:
  - It is a string.
  - It is not empty.
  - It contains no spaces.
  - It has no more than 10 characters.
- Validated the character's stats by ensuring:
  - All values are integers.
  - Each value is between 1 and 4.
  - The sum of all three stats is exactly 7.
- Used filled circles (**●**) to represent assigned points and empty circles (**○**) to represent remaining points.
- Returned the completed character sheet if all validations passed; otherwise, returned an appropriate error message.

## 📚 What I Learned

- Writing reusable functions.
- Validating user input.
- Using conditional statements effectively.
- Formatting strings for better readability.
- Returning meaningful error messages.
- Writing cleaner, more organized Python code.

## 📋 Example Output

```text
ren
STR ●●●●○○○○○○
INT ●●○○○○○○○○
CHA ●○○○○○○○○○
```

## 🎯 About This Project

- Built as part of my freeCodeCamp Python learning journey.
- Helped me understand the importance of validating inputs before processing data.
- Improved my confidence in writing structured and readable Python programs.

---

**Author:** Rashmi G
