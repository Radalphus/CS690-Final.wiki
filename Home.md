Welcome to the CS690-Final wiki!

# Meal Planner & Grocery Manager

## Assigned Scenario
Rachel opens her fridge to grab breakfast but realizes she's out of eggs and milk. "Didn't I just buy groceries a few days ago?" she wonders. She often forgets what she has at home and ends up making extra trips to the store.

At work, Rachel scrolls through a food blog and finds a recipe she'd love to try. "I should make this for dinner," she thinks, but she doesn't know if she has all the ingredients. She scribbles a note in her phone but knows she'll probably forget to check it later.

Over lunch, Rachel chats with a friend who meal preps every Sunday. "It saves time and money," her friend says. Rachel likes the idea but struggles to plan meals in advance. "I never know what I'll be in the mood for," she admits.

After work, Rachel stops by the grocery store to pick up a few things but forgets half of what she needs. "I should have made a list," she mutters, realizing she bought things she already had at home while missing the key ingredients she needed.

As Rachel prepares dinner, she wishes she had a better system to plan meals and track grocery needs. "If I could organize my meals for the week and generate a grocery list automatically, shopping and cooking would be so much easier," she resolves.

## Business Requirement
The system shall provide a comprehensive meal planning and grocery management solution that helps users organize weekly meals, track pantry inventory, and generate automated shopping lists to reduce food waste and shopping trips.

## Use Cases

### UC1: Manage Pantry Inventory
**Description:** Users can add, update, view, and remove items from their home pantry inventory to keep track of what food they have available.

- Functional Requirements:
  - [FR1: System shall allow users to add items to pantry inventory](https://github.com/Radalphus/CS690-Final/issues/1)
  - [FR2: System shall allow users to update and remove pantry items](https://github.com/Radalphus/CS690-Final/issues/2)

### UC2: Plan Weekly Meals
**Description:** Users can create a meal plan for the week by assigning meals to specific days, helping them prepare in advance.

- Functional Requirements: 
  - [FR3: System shall allow users to create a weekly meal plan](https://github.com/Radalphus/CS690-Final/issues/3)
  - [FR4: System shall allow users to link recipes to meal plans](https://github.com/Radalphus/CS690-Final/issues/4)

### UC3: Generate Shopping List
**Description:** Users can automatically generate a shopping list based on planned meals and current pantry inventory.

- Functional Requirements: 
  - [FR5: System shall automatically generate shopping list from meal plan](https://github.com/Radalphus/CS690-Final/issues/5)
  - [FR6: System shall exclude pantry items from shopping list](https://github.com/Radalphus/CS690-Final/issues/6)

### UC4: Search and Save Recipes
**Description:** Users can search for recipes and save them to their personal recipe collection for future meal planning.

- Functional Requirements: 
  - [FR7: System shall allow users to add and save recipes](https://github.com/Radalphus/CS690-Final/issues/7)
  - [FR8: System shall allow users to view and search saved recipes](https://github.com/Radalphus/CS690-Final/issues/8)

### UC5: Track Food Expiration Dates
**Description:** Users can track expiration dates of pantry items to minimize food waste and be reminded of items expiring soon.

- Functional Requirements: 
  - [FR9: System shall allow users to add expiration dates to pantry items](https://github.com/Radalphus/CS690-Final/issues/9)
  - [FR10: System shall display items expiring soon](https://github.com/Radalphus/CS690-Final/issues/10)

## Non-Functional Requirements

### NFR1: Usability - System must have intuitive menu navigation

[NFR1: Usability - System must have intuitive menu navigation](https://github.com/Radalphus/CS690-Final/issues/11)

The console interface shall provide clear, numbered menu options and straightforward prompts that allow users to quickly navigate between pantry management, meal planning, and shopping list features.

## Constraints
1. The UI will be console-based
2. Must use dotnet version 10

## Prioritization

### Use Case Priority
- **High Priority:** UC1 (Manage Pantry Inventory), UC3 (Generate Shopping List)
- **Medium Priority:** UC2 (Plan Weekly Meals), UC4 (Search and Save Recipes)
- **Low Priority:** UC5 (Track Food Expiration Dates)

**Reasoning:** UC1 and UC3 directly solve Rachel's immediate issues of forgetting what she has at home and making incomplete shopping lists. UC2 and UC4 support her desire to plan better but require the foundation of UC1. UC5 is valuable for reducing waste but is not critical to the core workflow of meal planning and shopping.

### Functional Requirements Priority
- **High Priority:** FR1, FR2, FR3, FR5, FR6
- **Medium Priority:** FR4, FR7, FR8
- **Low Priority:** FR9, FR10

**Reasoning:** High priority FRs enable the core inventory tracking and shopping list generation that Rachel needs immediately. Medium priority FRs enhance the planning experience. Low priority FRs add convenience but aren't essential for basic functionality.

### Non-Functional Requirements Priority
- **High Priority:** NFR1

**Reasoning:** Usability is critical because Rachel is a busy individual who needs to quickly access features while shopping or during limited planning time. A complex or confusing interface would prevent adoption of the system.

### Prototype
[Link to Prototype Page](https://github.com/Radalphus/CS690-Final/wiki/Prototype)

# Design

### Domain Model
[Link to Domain Model](https://github.com/Radalphus/CS690-Final/wiki/Domain-Model)

### Activity Diagrams
[Link to Activity Diagrams](https://github.com/Radalphus/CS690-Final/wiki/Activity-Diagrams)

### UI Design
[Link to UI Design](https://github.com/Radalphus/CS690-Final/wiki/UI-Design)

### Architecture
[Link to Architecture](https://github.com/Radalphus/CS690-Final/wiki/Architecture)