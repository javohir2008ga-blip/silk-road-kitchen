# Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Language | TypeScript | Types catch mistakes early, and the agent writes better code with them |
| Framework | React Native with **Expo** | One codebase for Android and iPhone (Aziza's requirement) |
| Navigation | Expo Router (file-based, tabs) | Comes with the default Expo template |
| Data | Mock data in TypeScript files (`data/menu.ts`, `data/tables.ts`), no server yet | The first version is a prototype; mock data is the simplest thing that works |
| Saving bookings | AsyncStorage (`@react-native-async-storage/async-storage`) on the phone | Bookings stay in "My bookings" after the app is closed, and we need no server |
| Styling | React Native `StyleSheet` | Simple, no extra library |

## Look and feel (for Aziza's parents)
- Brand colours: terracotta `#B5472B` for buttons, cream `#FFF8EC` for the
  background, dark text `#222222`
- Buttons at least 56 px high, button text at least 18 pt
- Other text at least 16 pt
- Prices always written like `55 000 UZS`
- One main action per screen

## Data model
The data model follows the class diagram in `docs/uml/`.

- `Customer`: `name: string`, `phone: string`
- `Table`: `number: number`, `seats: number`
- `MenuItem`: `name`, `category`, `price` (number, UZS), `prepTime` (number, minutes)
- `Booking`: `id`, `date`, `time`, `guests`, `status` (`'requested' | 'confirmed' | 'cancelled'`),
  the customer and the table
- `PreOrder`: belongs to exactly one booking (a booking has at most one pre-order)
- `OrderItem`: one `MenuItem` and a `quantity`; a pre-order has one or more
- Functions from the diagram: `isFree(date, time)`, `confirm()`, `cancel()`,
  `total()`, `startCookingTime()`, `subtotal()`

## Business rules
- A table is free if it has enough seats and no other booking at that date and time
- A pre-order can be made or changed only until 2 hours before the booking
- `total()` is the sum of `subtotal()` (price x quantity) of all order items
- `startCookingTime()` is the booking time minus the longest preparation time
  of the dishes in the pre-order

## Running the app
- `npx expo start`, then scan the QR code with the Expo Go app,
  or press `w` to open the app in a web browser.

## What we are not using
- No backend server or database in the first version
- No state management library (React `useState` and React Context are enough)
- No UI component library
- No payment service
