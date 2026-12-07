# Text inside an app or a website

The reader is a user doing something else. They scan UI text instead of reading it, and they stop as soon as they know what to click. They don't know your code, and many of them are not native English speakers.

The tone depends on the product. A game can be playful, and a bank app is calm and exact. Match what the rest of the product already says, and keep it the same across screens. For store pages, landing pages and other copy that sells, see [marketing.md](marketing.md).

## Say less

UI text is where overexplaining hurts most. A game designer rejected a more detailed placement error with "we don't overexplain, the player has eyes". The game shows a short generic message like "Can't place here", and the player can see why on the screen.

- Don't repeat the title in the body with other words.
- Don't explain every possible reason for a failure. Give the one the user can act on, or a short generic message.

## Buttons and labels

Buttons usually work best as a verb that says what happens: Save, Delete, Buy, Install. In a confirmation dialog, the buttons should make sense without reading the question. Labels name the thing. Follow the product's capitalization, and keep it consistent.

## Errors

An error usually says what went wrong and what the user can do about it, in a sentence or two. Talk about what the user did or wants, not what the program is unhappy with. Leave out technical details like error codes, class names and HTTP statuses, unless the reader is a developer. If you don't know the cause, don't guess one.

## Pictures and jargon

Invented images hurt more here than anywhere, because the reader has no time to decode them. In one review of an SDK's demo screens, these were all sent back: payments that "go through", "arrive" or "land", the SDK "delivering" things, and an error saying a server "returned a status this SDK version cannot read". The replacements were plain: messages like "Unknown X. Update the SDK." and "you will still receive your purchase".

Plain doesn't have to mean informal. The same review kept "The payment window has been opened in your browser" and "Your purchase is being delivered", because they were already exact.
