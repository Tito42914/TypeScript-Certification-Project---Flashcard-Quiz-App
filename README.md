# Flashcard Quiz App

This project was completed as part of my freeCodeCamp Front End Development Libraries coursework, using plain TypeScript with provided HTML and CSS.

The objective was to build a small flashcard app that stores flashcard data, displays the current card, flips the card when clicked, allows new cards to be added through a form, and deletes the current card while returning to the previous card.

## Learning Objectives

- Define a TypeScript interface for structured flashcard data.
- Create a typed collection using `FlashCard[]`.
- Use a custom error class with `InvalidUserInputError`.
- Select DOM elements with TypeScript type assertions.
- Render dynamic flashcard content into the page.
- Add click and submit event handlers using vanilla DOM APIs.
- Add and remove CSS classes with `classList`.
- Update an array of cards using `push()` and `pop()`.
- Validate form input before adding new data.
- Practise connecting TypeScript logic to existing HTML and CSS.

## Key Features

- Displays flashcard question and answer data.
- Adds the `flipped` class when the flashcard is clicked.
- Allows users to add new flashcards with question and answer text.
- Throws an `InvalidUserInputError` when either form field is empty.
- Deletes the current flashcard and updates the displayed card.
- Uses a typed `currentCards` collection to store flashcard data.

## Notes

This was a coursework-focused lab rather than a full production app. The main goal was to practise TypeScript interfaces, typed arrays, custom errors, DOM selection, event handling, and basic state management with vanilla TypeScript.