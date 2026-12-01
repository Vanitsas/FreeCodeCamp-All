# Build a Lunch Picker Program

A beginner JavaScript lab completed as part of the [freeCodeCamp](https://www.freecodecamp.org/) curriculum.

## 📌 About

In this lab, a program is built to manage a lunch menu stored in an array. Lunch items can be added to or removed from the start and end of the menu, a random lunch can be picked, and the whole menu can be displayed. Each function also handles the case where the menu is empty.

## 🧠 Concepts Practiced

- Creating and passing arrays to functions
- `push()` and `unshift()` to add items to the end and start of an array
- `pop()` and `shift()` to remove items from the end and start of an array
- Returning the updated array from a function
- `Math.random()` and `Math.floor()` to pick a random index
- `join()` to turn an array into a readable string
- `if...else` for handling empty arrays
- Template literals with `${}`

## 💻 How to Run

1. Copy the code into your browser's developer console, or
2. Run it with Node.js:

```bash
node index.js
```

The file only defines the functions. To try them out, add calls at the bottom, for example:

```javascript
addLunchToEnd(lunches, "Tacos");
addLunchToStart(lunches, "Sushi");
showLunchMenu(lunches);
getRandomLunch(lunches);
removeLastLunch(lunches);
removeFirstLunch(lunches);
showLunchMenu(lunches);
```

## 📄 Example Output

```
Tacos added to the end of the lunch menu.
Sushi added to the start of the lunch menu.
Menu items: Sushi, Tacos
Randomly selected lunch: [Sushi or Tacos]
Tacos removed from the end of the lunch menu.
Sushi removed from the start of the lunch menu.
The menu is empty.
```

## 📄 Test Cases

| Call | Expected Result |
|------|----------------|
| `addLunchToEnd(lunches, "Tacos")` | Logs `Tacos added to the end of the lunch menu.` |
| `addLunchToEnd(["Pizza", "Tacos"], "Burger")` | Returns `["Pizza", "Tacos", "Burger"]` |
| `addLunchToStart(["Burger", "Sushi"], "Pizza")` | Returns `["Pizza", "Burger", "Sushi"]` |
| `removeLastLunch(["Stew", "Soup", "Toast"])` | Logs `Toast removed from the end of the lunch menu.` |
| `removeFirstLunch(["Salad", "Eggs", "Cheese"])` | Logs `Salad removed from the start of the lunch menu.` |
| `removeLastLunch([])` | Logs `No lunches to remove.` |
| `getRandomLunch([])` | Logs `No lunches available.` |
| `showLunchMenu(["Greens", "Corns", "Beans"])` | Logs `Menu items: Greens, Corns, Beans` |
| `showLunchMenu([])` | Logs `The menu is empty.` |

## 🔗 Lab Link

[freeCodeCamp - Build a Lunch Picker Program](https://www.freecodecamp.org/learn/javascript-v9/#lab-lunch-picker-program)
