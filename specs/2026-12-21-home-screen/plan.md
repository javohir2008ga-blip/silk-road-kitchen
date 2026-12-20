# Plan: Home screen (Phase 1)

## 1. Clean the project
1. Run `npm run reset-project` to remove the Expo example code.
2. Check that `npx expo start` still opens an empty app.

## 2. Tab bar
1. Make three tabs with Expo Router: Home, Menu, My Bookings.
2. Menu and My Bookings are empty screens with only a title for now.

## 3. Home screen
1. Show the restaurant name "Silk Road Kitchen" at the top.
2. Show a restaurant photo (placeholder image is fine).
3. Show the opening hours "Open daily 11:00-23:00".
4. Add two big buttons: "Book a table" and "View menu".
5. "View menu" opens the Menu tab. "Book a table" does nothing yet
   (it will be connected in Phase 3).

## 4. Check
1. Run `npx tsc --noEmit`.
2. Tell the student how to see the screen.
