# Lab 10 - Review: Recipe Box

## A Note on AI

AI assistants are welcome in this course, but use them to get unstuck, not to do the work. This lab is TypeScript, and an AI will happily make a red squiggle go away with `any` or `!` in places where they hide a real mistake. If you are stuck, paste **your** code and the error message and ask what the error means. Never keep code you could not explain line by line to a classmate.

## Overview

You build one app, **Recipe Box**, in TypeScript. Its recipes live in Cloud Firestore, and the app reads, adds and deletes them with `fetch`. Each part reviews an earlier week. Plan for about 60 minutes.

- Part 1 puts three recipes in Firestore and describes them with types (Weeks 8 and 10).
- Part 2 loads them into a list, with a spinner and an error screen (Weeks 5 and 8).
- Part 3 adds a vegetarian filter (Weeks 2 and 5).
- Part 4 adds new recipes to Firestore (Weeks 2 and 10).
- Part 5 deletes a recipe with a long press (Weeks 6 and 10).

Because every part builds on the one before, do them in order. Your submitted Snack shows the finished app, and it is marked against all five parts.

## Setup

1. Open the React Native Playground (Snack) at https://snack.expo.dev and sign in.
2. Rename the Snack to `WEB530 Lab 10 - Your Name` (click the name at the top left).
3. Set the Expo version at the bottom right to **v54.0.0**, the version the course notes use.
4. Rename `App.js` to `App.tsx`: hover over it in the file list, open its menu (the three dots on the left) and choose **Rename to App.tsx**.
5. Add a new file named `styles.ts` in the same folder as `App.tsx`.
6. Replace the contents of `package.json`, `App.tsx` and `styles.ts` with the three starter files below.
7. Click **Save** so the Snack gets a permanent link.

Starter for `package.json`:

```json
{
  "dependencies": {
    "react-native-paper": "4.9.2",
    "@expo/vector-icons": "^15.0.3"
  }
}
```

Starter for `App.tsx`:

```tsx
import { useState, useEffect } from "react";
import {
  View,
  Text,
  TextInput,
  Switch,
  Pressable,
  FlatList,
  ActivityIndicator,
} from "react-native";
import styles from "./styles";

// Part 1: your project ID, from Settings, General in the Firebase console.
const PROJECT_ID = "your-project-id";
const FIRESTORE_URL = `https://firestore.googleapis.com/v1/projects/${PROJECT_ID}/databases/(default)/documents`;

export default function MyApp() {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Recipe Box</Text>
    </View>
  );
}
```

Starter for `styles.ts`:

```ts
import { StyleSheet } from "react-native";

export default StyleSheet.create({
  container: {
    flex: 1,
    paddingTop: 60,
    paddingHorizontal: 16,
    backgroundColor: "#fafaf7",
  },
  title: { fontSize: 28, fontWeight: "700", marginBottom: 12 },

  // The add form
  form: { gap: 8, marginBottom: 12 },
  input: {
    borderWidth: 1,
    borderColor: "#ccc",
    borderRadius: 8,
    padding: 10,
    backgroundColor: "white",
  },
  switchRow: { flexDirection: "row", alignItems: "center", gap: 8 },
  switchLabel: { fontSize: 16 },
  button: {
    alignItems: "center",
    padding: 12,
    borderRadius: 8,
    backgroundColor: "#d35400",
  },
  buttonDisabled: { backgroundColor: "#bdbdbd" },
  buttonText: { color: "white", fontSize: 16 },
  error: { color: "#c0392b", fontSize: 14, marginBottom: 8 },

  // The list
  listHeader: { gap: 8, paddingVertical: 8 },
  count: { fontSize: 16, color: "#555" },
  row: {
    padding: 14,
    marginBottom: 8,
    borderRadius: 8,
    backgroundColor: "white",
  },
  rowTitle: { fontSize: 17, fontWeight: "600" },
  rowDetail: { fontSize: 14, color: "#666", marginTop: 2 },
  badge: { fontSize: 13, color: "#27ae60", marginTop: 4 },
  empty: { fontSize: 16, color: "#666", textAlign: "center", marginTop: 24 },
  hint: { fontSize: 13, color: "#999", textAlign: "center", marginTop: 8 },
  center: { flex: 1, alignItems: "center", justifyContent: "center", gap: 12 },

  // Any Pressable while it is held down
  pressed: { opacity: 0.6 },
});
```

Every style you need is already in `styles.ts`, so you can spend the lab on the code.

## Rules

- `App.tsx` must have **no red squiggles** when you submit. Snack runs the app even with type errors, so scroll through the whole file and look for them. The "No errors" indicator at the bottom does not count type errors.
- No `any`, anywhere. Use `!` only where the course notes did: on the id taken from the end of a document's `name`.
- Every style is in `styles.ts`. There are **no** inline `style={{ ... }}` objects. A `Pressable` style function that returns an array of styles is fine.
- Whenever new state depends on the old state, use the updater form: `setX((prev) => ...)`.
- Never put real or personal data in your database. In test mode, anyone who knows your project ID can read and change it.

## Running Your App

- Everything in this lab runs on **Web**. `fetch` to Firestore works the same in the browser and on a phone.
- Use the same Firebase project as Lab 8. The recipes go in a new collection beside your products, so nothing from Lab 8 changes. If you do not have a project, create one as in Lab 8 Part 1: a **Web** app, and a Firestore database in **test mode**.

## Submission

- Submit **one** Snack link to the `Lab 10` assessment in Blackboard. After you save, the link looks like `https://snack.expo.dev/@yourname/web530-lab-10-...`.
- Your Snack must keep your real `PROJECT_ID`, so your marker can see your recipes.
- The lab is due Friday, December 11 at 11:59 PM.
- Only students who participate in class and hand in a lab slip can receive marks for this lab, even though it is due after class.
- Before submitting, save one last time and open your link in a private browser window to confirm it loads without signing in.

## Part 1 - Recipes in Firestore (1 point)

Put three recipes in your database, then describe them in TypeScript.

- In the Firebase console, open **Firestore** and start a collection named `recipes`. Add three documents, each with an **Auto-ID** and these three fields, spelled exactly the same:
  - `title`, type **string**
  - `minutes`, type **int64** (a whole number)
  - `vegetarian`, type **boolean**
- Use any three recipes you like. At least one must be vegetarian and at least one must not.
- Put your project ID in `PROJECT_ID`. Then open the collection URL in a browser tab, with your project ID in place of `your-project-id`, and check that your three recipes are in the `documents` array:

```
https://firestore.googleapis.com/v1/projects/your-project-id/databases/(default)/documents/recipes
```

- In `App.tsx`, above `MyApp`, add:
  - An interface, `Recipe`, for the plain recipe the screen uses: `id`, `title`, `minutes` and `vegetarian`, each with the right type.
  - An interface, `FirestoreDocument`, for one document as Firestore sends it: its `name`, and its optional `fields`, each field wrapped in the object that names its type.
  - A function, `toRecipe(doc: FirestoreDocument): Recipe`, that unwraps one document. A missing field gets a default (`"Untitled"`, `0` or `false`), so one bad document cannot crash the list.

If the URL shows a `403` with `PERMISSION_DENIED`, your database's **Rules** tab no longer allows the `recipes` collection, for example because you published the Week 10 rules for `books`. Set the rules back to test mode's, or add a `match /recipes/{recipeId}` block that allows read and write.

Hint: Look at what the browser shows for one document before writing the types. A whole number arrives as a **string**, and a boolean arrives as a real `true` or `false`. The Week 10 notes unwrap books the same way.

## Part 2 - Load the Recipes (1 point)

Show the recipes from Firestore.

- When the app opens, a spinner (`ActivityIndicator` inside `center`) shows until the recipes arrive.
- The recipes appear in a `FlatList`, quickest first. Recipes that take the same time are in title order.
- Each row (`row`) shows the title (`rowTitle`), the time (`rowDetail`), for example `25 min`, and, for a vegetarian recipe only, `Vegetarian` (`badge`).
- Above the rows, the list header (`listHeader`) reads `Recipes: 3` in the `count` style.
- With no documents in the collection, the list shows `No recipes yet.` in the `empty` style.
- If the request fails, the screen shows `Could not load the recipes.` (`error`) and a **Try Again** button (`button`, `buttonText`) inside `center`, instead of the list. Try Again shows the spinner and tries again.

Requirements:

- Write `getRecipes(): Promise<Recipe[]>` outside the component. It checks `res.ok` and throws when it is false, handles an empty collection (which comes back as `{}`), and returns the recipes unwrapped and sorted.
- Give each piece of state a type where TypeScript cannot work it out: the recipes start as an empty array, and the error message starts as `null`.
- Each row is its own component, `RecipeRow`, with a props interface.

Test the error screen: change one letter of `PROJECT_ID`, reload, then put it back and press **Try Again**.

Hint: In Snack, a `FlatList` does not work out the type of `item` from `data`. Annotate it as the Week 8 notes did: `renderItem={({ item }: { item: Recipe }) => ...}`.

## Part 3 - Vegetarian Only (1 point)

Let the user hide the recipes that are not vegetarian.

- In the list header, above the count, a `Switch` labelled `Vegetarian only` (`switchRow`, `switchLabel`) starts off.
- When it is on, the list shows only vegetarian recipes, and the count reads `Recipes: 2 of 3`. When it is off, the count reads `Recipes: 3` again.

Requirements:

- One boolean piece of state holds the switch. The filtered list is worked out on every render, not kept in state.

## Part 4 - Add a Recipe (1 point)

Add new recipes to Firestore from the app.

- Above the list, not inside its header, a form (`form`) has a `Title` text box, a `Minutes` text box with a number keyboard (`input`), a `Vegetarian` switch, and an **Add Recipe** button.
- Pressing Add Recipe with an empty title, or a time that is not a whole number of at least 1, shows `Enter a title and a whole number of minutes.` (`error`) and sends nothing.
- Otherwise the app saves the recipe to Firestore. While it saves, the button reads `Adding...`, is disabled, and also uses `buttonDisabled`.
- The new recipe appears in the list in the right place, the count goes up, and the form clears. It also appears in the Firebase console.
- If the save fails, the app shows `Could not add the recipe. Try again.` and keeps what the user typed.

Requirements:

- Write `addRecipe(recipe: NewRecipe): Promise<Recipe>` outside the component, where `NewRecipe` is a recipe with no `id`. It `POST`s the wrapped fields to the **collection** URL and returns the recipe Firestore sends back.
- Add the returned recipe to state with the updater form. Do **not** fetch the whole list again.

Hint: `Omit<Recipe, "id">` is a quick way to write `NewRecipe`, or you can write a second interface as the Week 10 notes did. A text box always gives a string, so convert the minutes with `Number` before checking them. Put the form in the list header and the text box loses focus after every key: the header is rebuilt on every render.

## Part 5 - Delete a Recipe (1 point)

Let the user remove a recipe.

- Long-pressing a row deletes that recipe from Firestore and removes it from the list. The count goes down.
- Under the list, a hint reads `Long-press a recipe to delete it.` in the `hint` style, but only while there is at least one recipe.
- If the delete fails, the row stays and the app shows `Could not delete` and the recipe's title, for example `Could not delete Chili.`

Requirements:

- Write `deleteRecipe(id: string): Promise<void>` outside the component. It sends `DELETE` to the **document** URL.
- `RecipeRow`'s props interface gains a function prop for the long press, with its parameter typed. `RecipeRow` does not call Firestore itself.
- Remove the recipe from state with the updater form.

Test the failure: temporarily add `/x` to the end of the URL in `deleteRecipe`, long-press a row, and check the message. Put it back. (A wrong id is not a failure: Firestore answers a delete of a document that does not exist with `200`.)

Hint: Use `ListFooterComponent` for the hint. `onLongPress` is a `Pressable` prop. Hold the mouse button down for about half a second on Web.
