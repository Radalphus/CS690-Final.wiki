# Developer Documentation

## Project Overview
This project is a console-based application built using C# and .NET. It allows users to manage pantry items, plan meals, generate shopping lists, and store recipes.

---

## Project Structure

CS690/
├── Program.cs  
├── PantryMenu.cs  
├── MealPlanMenu.cs  
├── ShoppingListMenu.cs  
├── RecipeMenu.cs  
├── ExpirationMenu.cs  
├── Models.cs  
├── DataStore.cs  
├── Helpers.cs  

---

## Modules Explained

- Program.cs  
  Entry point of the application. Displays the main menu and routes user input to different features.

- PantryMenu.cs  
  Handles adding, updating, and removing pantry items.

- MealPlanMenu.cs  
  Handles creating and managing weekly meal plans.

- ShoppingListMenu.cs  
  Generates a shopping list based on meals and pantry inventory.

- RecipeMenu.cs  
  Handles adding, searching, updating, and deleting recipes.

- ExpirationMenu.cs  
  Displays items that are close to expiring.

- Models.cs  
  Defines data models such as pantry items, recipes, and meal entries.

- DataStore.cs  
  Handles saving and loading data using a JSON file.

- Helpers.cs  
  Contains shared helper methods for user input and formatting.

---

## Data Storage
The application stores all data in a local file named `data.json`.  
This allows the data to persist between runs of the application.

---

## Running the Application

To run the application:

1. Open a terminal in the project folder  
2. Run the command:

dotnet run  

---

## Development Notes

- This project is designed as a console application for simplicity  
- The focus of this iteration is functionality and usability  
- Testing and advanced modular design are not included in this version  

---

## Building for Release

To build the application:

dotnet publish