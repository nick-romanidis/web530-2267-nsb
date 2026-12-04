# Lab 9 - Review: Flashcards

## A Note on AI

AI assistants are welcome in this course, but use them to get unstuck, not to do the work. This is a review lab: every part uses something you have already done this term, so the notes from that week are the best place to look first. If you are still stuck, paste **your** code and ask what concept you are missing, rather than asking for the answer. Never keep code you could not explain line by line to a classmate.

## Overview

You build one app, **Flashcards**, that quizzes you on this course. Each part adds to it and reviews an earlier week. Plan for about 60 minutes.

- Part 1 lists the cards in a `FlatList` (Weeks 2, 3 and 5).
- Part 2 filters the deck by topic with a row of buttons (Weeks 3, 5 and 6).
- Part 3 opens a card on its own screen and flips it (Weeks 4 and 6).
- Part 4 remembers which cards you know, on both screens (Weeks 2 and 4).
- Part 5 times how long you think before you flip (Week 2).

Because every part builds on the one before, do them in order. Your submitted Snack shows the finished app, and it is marked against all five parts.

## Setup

1. Open the React Native Playground (Snack) at https://snack.expo.dev and sign in.
2. Rename the Snack to `WEB530 Lab 9 - Your Name` (click the name at the top left).
3. Set the Expo version at the bottom right to **v54.0.0**. The navigation packages below are the versions for SDK 54, and Snack now opens newer Snacks on a later version.
4. In the file list on the left, add two new files named `cards.js` and `styles.js` in the same folder as `App.js`.
5. Replace the contents of `package.json`, `App.js`, `cards.js` and `styles.js` with the four starter files below.
6. Click **Save** so the Snack gets a permanent link.

Starter for `package.json`:

```json
{
  "dependencies": {
    "react-native-paper": "4.9.2",
    "@expo/vector-icons": "^15.0.3",
    "@react-navigation/native": "^7.0.0",
    "@react-navigation/native-stack": "^7.0.0",
    "react-native-screens": "~4.16.0",
    "react-native-safe-area-context": "~5.6.0",
    "jotai": "*",
    "@types/react": "*"
  }
}
```

Starter for `App.js`:

```jsx
import { View, Text } from "react-native";
import { NavigationContainer } from "@react-navigation/native";
import { createNativeStackNavigator } from "@react-navigation/native-stack";
import { CARDS, TOPICS } from "./cards";
import styles from "./styles";

const Stack = createNativeStackNavigator();

function DeckScreen() {
  return (
    <View style={styles.screen}>
      <Text style={styles.headerText}>The deck goes here.</Text>
    </View>
  );
}

export default function MyApp() {
  return (
    <NavigationContainer>
      <Stack.Navigator>
        <Stack.Screen
          name="Deck"
          component={DeckScreen}
          options={{ title: "Flashcards" }}
        />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

Starter for `cards.js`:

```js
// The flashcards. You do not need to change this file.
export const TOPICS = ["Hooks", "Styling", "Navigation", "Lists"];

export const CARDS = [
  {
    id: "1",
    topic: "Hooks",
    question: "Which hook gives a component a value that it remembers between renders?",
    answer: "useState. Calling its setter changes the value and re-renders the component.",
  },
  {
    id: "2",
    topic: "Hooks",
    question: "When does a useEffect with an empty dependency array run?",
    answer: "Once, after the first render. Its clean-up function runs when the component goes away.",
  },
  {
    id: "3",
    topic: "Hooks",
    question: "Why write setCount((prev) => prev + 1) instead of setCount(count + 1)?",
    answer: "The updater is always given the latest value, so updates made close together are not lost.",
  },
  {
    id: "4",
    topic: "Styling",
    question: "Which way does a React Native View lay out its children by default?",
    answer: "In a column, top to bottom. flexDirection: \"row\" puts them side by side.",
  },
  {
    id: "5",
    topic: "Styling",
    question: "What does flex: 1 do on a screen's outer View?",
    answer: "It makes the View grow to fill all the space its parent gives it.",
  },
  {
    id: "6",
    topic: "Styling",
    question: "How do you give one component two styles?",
    answer: "Pass an array: style={[styles.a, styles.b]}. When both set the same property, the last one wins.",
  },
  {
    id: "7",
    topic: "Navigation",
    question: "What does navigation.navigate() do when you name the screen you are already on?",
    answer: "Nothing. It stays put. navigation.push() always adds another copy of the screen.",
  },
  {
    id: "8",
    topic: "Navigation",
    question: "How does a screen read the params it was sent?",
    answer: "From route.params, which the navigator passes to every screen as the route prop.",
  },
  {
    id: "9",
    topic: "Navigation",
    question: "Why use a Jotai atom instead of params for data that several screens change?",
    answer: "Params send a copy one way, into the next screen. An atom is shared, so every screen that reads it updates when it changes.",
  },
  {
    id: "10",
    topic: "Lists",
    question: "Why use a FlatList instead of map() inside a ScrollView for a long list?",
    answer: "A FlatList only renders the rows near the screen, so a long list stays fast.",
  },
  {
    id: "11",
    topic: "Lists",
    question: "What is a row's key for?",
    answer: "It lets React tell the rows apart between renders. It must be unique and must not change.",
  },
  {
    id: "12",
    topic: "Lists",
    question: "Which FlatList prop shows something when there are no rows?",
    answer: "ListEmptyComponent.",
  },
];
```

Starter for `styles.js`:

```js
import { StyleSheet } from "react-native";

export default StyleSheet.create({
  // Deck screen
  screen: { flex: 1, backgroundColor: "#f2f2f7" },
  header: { padding: 16, gap: 4 },
  headerText: { fontSize: 16, color: "#3c3c43" },
  chipRow: { gap: 8, paddingHorizontal: 16, paddingBottom: 8 },
  chip: {
    paddingVertical: 6,
    paddingHorizontal: 14,
    borderRadius: 16,
    borderWidth: 1,
    borderColor: "#5856d6",
    backgroundColor: "white",
  },
  chipSelected: { backgroundColor: "#5856d6" },
  chipText: { fontSize: 14, color: "#5856d6" },
  chipTextSelected: { color: "white" },
  row: {
    marginHorizontal: 16,
    marginBottom: 8,
    padding: 14,
    borderRadius: 8,
    backgroundColor: "white",
  },
  rowTopic: { fontSize: 12, color: "#8e8e93", textTransform: "uppercase" },
  rowQuestion: { fontSize: 16, marginTop: 4 },
  badgeKnown: { fontSize: 13, color: "#248a3d", marginTop: 6 },
  badgeLearning: { fontSize: 13, color: "#c93400", marginTop: 6 },

  // Study screen
  studyScreen: { flex: 1, padding: 24, gap: 16, backgroundColor: "#f2f2f7" },
  card: {
    minHeight: 220,
    justifyContent: "center",
    padding: 24,
    borderRadius: 12,
    backgroundColor: "white",
  },
  cardAnswer: { backgroundColor: "#e5e5ff" },
  cardLabel: { fontSize: 12, color: "#8e8e93", textTransform: "uppercase" },
  cardText: { fontSize: 20, marginTop: 8 },
  cardHint: { fontSize: 13, color: "#8e8e93", marginTop: 16 },
  timer: { fontSize: 16, color: "#3c3c43", textAlign: "center" },
  buttonRow: { flexDirection: "row", gap: 10 },
  button: {
    flex: 1,
    alignItems: "center",
    padding: 12,
    borderRadius: 8,
    backgroundColor: "#248a3d",
  },
  buttonLearning: { backgroundColor: "#c93400" },
  buttonText: { color: "white", fontSize: 16 },
  notFound: { fontSize: 18, textAlign: "center", marginTop: 40 },

  // Any Pressable while it is held down
  pressed: { opacity: 0.6 },
});
```

Every style you need is already in `styles.js`, so you can spend the lab on the code. Read the style names before you start: they tell you which piece each one is for.

## Rules

- Every style is in `styles.js`. There are **no** inline `style={{ ... }}` objects anywhere in `App.js`. A `Pressable` style function that returns an array of styles, such as `({ pressed }) => [styles.row, pressed && styles.pressed]`, is fine.
- You may add styles if you want to, but only in `styles.js`, with names that describe what they are for.
- Do not change `cards.js`.
- Whenever new state depends on the old state, use the updater form: `setX((prev) => ...)`. This includes the Jotai setter in Part 4.

## Running Your App

- Everything in this lab runs on **Web**, so you do not need a phone. Check it on your phone in Expo Go as well if you like.

## Submission

- Submit **one** Snack link to the `Lab 9` assessment in Blackboard. After you save, the link looks like `https://snack.expo.dev/@yourname/web530-lab-9-...`.
- The lab is due Friday, December 11 at 11:59 PM.
- Only students who participate in class and hand in a lab slip can receive marks for this lab, even though it is due after class.
- Before submitting, save one last time and open your link in a private browser window to confirm it loads without signing in.

## Part 1 - The Deck (1 point)

Show every card in the deck.

- The Deck screen shows all 12 cards in a `FlatList`. Each row shows the card's topic in the `rowTopic` style and its question in the `rowQuestion` style, inside the `row` style.
- Above the rows, a header in the `header` style reads `12 cards`, in the `headerText` style.

Requirements:

- Each row is its own component, `CardRow`, that is given the card as a prop. `DeckScreen` does not build the row's `Text` elements itself.
- The header is the list's `ListHeaderComponent`, so it scrolls with the rows.
- The count comes from `CARDS.length`, not a typed-in `12`.

Hint: This is the FlatList example from Week 5 with a different item. Each card already has a unique `id`.

## Part 2 - Pick a Topic (1 point)

Let the user study one topic at a time.

- Above the count, a row of buttons reads `All`, `Hooks`, `Styling`, `Navigation`, `Lists`. Each button uses the `chip` and `chipText` styles, inside a horizontal `ScrollView` whose content uses the `chipRow` style.
- Pressing a button shows only that topic's cards. `All` shows every card again. The app opens on `All`.
- The selected button also uses `chipSelected` and `chipTextSelected`, so it stands out. Every button dims with the `pressed` style while it is held down.
- With a topic selected, the count reads `3 of 12 cards`. With `All` selected it still reads `12 cards`.

Requirements:

- Build the buttons from `TOPICS` with `map()`, not five hand-written buttons. `"All"` is not in `TOPICS`, so add it in front.
- One piece of state, `topic`, holds the selected button's label. The filtered list is worked out on every render from `CARDS` and `topic`. Do **not** keep it in state.
- Put the button row inside the `ListHeaderComponent`, so the whole screen scrolls as one.

Hint: `[styles.chip, selected && styles.chipSelected]` adds the second style only when `selected` is `true`. The Week 6 ScrollView example has a horizontal row.

## Part 3 - Study a Card (1 point)

Pressing a row opens the card on its own screen.

- Add a second screen to the stack, `Study`. Pressing a row on the Deck screen opens it, and the header's back arrow returns to the deck.
- The Study screen shows the card's question in a big pressable card: `card` style, with `Question` in the `cardLabel` style, the question in `cardText`, and `Tap to see the answer` in `cardHint`.
- Pressing the card flips it. It now uses `cardAnswer` as well, the label reads `Answer`, it shows the answer, and the hint reads `Tap to see the question`. Pressing it again flips it back.
- The header title is the card's topic, for example `Navigation`.
- Opening a different card always starts on its question.

Requirements:

- Send the Study screen **only** the card's `id` as a param. The screen looks the card up in `CARDS` itself.
- If no card has that id, the screen shows `Card not found.` in the `notFound` style instead of crashing. Test it by temporarily sending `id: "99"`, then put it back.
- Set the title in the `Study` screen's `options`, using the `route` the options function is given.

Hint: Week 4 passed a param and put it in the header. Here the param is the id, so the options function has to find the card before it has a topic to show.

## Part 4 - Mark What You Know (1 point)

Keep track of the cards you know.

- Under the card on the Study screen, two buttons sit side by side in the `buttonRow` style: `I knew it` (`button`) and `Still learning` (`button` plus `buttonLearning`). Each uses `buttonText` for its label and dims while pressed.
- Pressing either button saves the mark for that card and returns to the deck.
- On the deck, a row marked known shows `✓ Known` in the `badgeKnown` style, under the question. A row marked still learning shows `Still learning` in the `badgeLearning` style. An unmarked row shows neither.
- A second header line reads `Known: 4 of 12`, counting known cards across the whole deck, whatever topic is selected.
- Long-pressing a row on the deck clears its mark. A normal press still opens the card.
- Marking a card again replaces its old mark.

Requirements:

- Keep the marks in one Jotai atom, `marksAtom`, holding an object whose keys are card ids and whose values are `"known"` or `"learning"`. It starts as `{}`.
- Both screens use the atom. Do **not** pass the marks as params.
- Every change to the atom uses the updater form and makes a new object. Clearing a mark copies the object first, then removes the key from the copy.

Hint: The Handling State Across Screens example in Week 4 keeps an atom in sync between a list screen and a details screen. `onLongPress` is a `Pressable` prop, the same as `onPress`.

## Part 5 - Thinking Time (1 point)

See how long you think before you flip a card.

- Between the card and the buttons, the Study screen shows `Thinking time: 0 s` in the `timer` style. It counts up by one every second while the question shows.
- Flipping to the answer pauses the count. Flipping back to the question carries on from the same number.
- Every card starts at `0 s` when it is opened.

Requirements:

- Use `setInterval` in a `useEffect` whose dependency array is `[flipped]`, with a clean-up function that calls `clearInterval`.
- Add a comment above the effect explaining, in your own words, two things that would go wrong without the clean-up.
- The seconds go up with the updater form.

Test it: flip the card back and forth a few times. The count should still go up by exactly one each second. Then go back to the deck and open the card again: it starts at `0 s`.

Hint: When the effect runs while the answer is showing, it has nothing to start. It can `return` before calling `setInterval`.
