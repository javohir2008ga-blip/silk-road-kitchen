# Roadmap

Phases are small: each one is a slice of the app that can be built, checked
and merged on its own.

## Phase 1 — Home screen
- [ ] Remove the example code of the Expo template (`npm run reset-project`)
- [ ] Tab bar with Home, Menu and My Bookings
- [ ] Home screen as in `docs/wireframes/`: restaurant name, photo, opening
      hours, "Book a table" and "View menu" buttons

## Phase 2 — Menu
- [ ] Mock data for menu items, following the `MenuItem` class
- [ ] Menu screen grouped by category, with photo, name and price in UZS
- [ ] Dish details screen

## Phase 3 — Book a table
- [ ] Mock data for tables (`Table` class: number and seats) and the `isFree(date, time)` function
- [ ] "Book a table" screen as in `docs/wireframes/04-book-a-table.png`:
      date, time, number of guests
- [ ] "Check free tables" button: find a free table for that date, time and guests
      (follow `findFreeTable` in the sequence diagram)
- [ ] If a table is free, show "A table for N is free"; if not, suggest another time
      (the "no" branch of the user flow)
- [ ] "Book a table" buttons on Home and Dish details open this screen

## Phase 4 — Pre-order
- [ ] `PreOrder` and `OrderItem` types with `total()` and `subtotal()`
- [ ] Pre-order screen as in the wireframe: chosen dishes, quantities with - and +,
      "Add a dish" (choose from the menu), total in UZS
- [ ] "Skip pre-order" option
- [ ] Pre-order is allowed only at least 2 hours before the booking; otherwise
      show a clear message

## Phase 5 — Confirm the booking
- [ ] `Booking` and `Customer` types with `confirm()` and `cancel()` and the status
- [ ] Ask the guest for name and phone
- [ ] "Confirm booking": create the booking and the pre-order, save them with AsyncStorage,
      make a confirmation number
- [ ] Simulate "send to kitchen" (a function with `startCookingTime()` and the list
      of dishes and quantities, shown in the console)
- [ ] Booking confirmed screen as in the wireframe

## Phase 6 — My Bookings
- [ ] My bookings screen: list of saved bookings with date, time, guests, table,
      status and pre-order
- [ ] "Cancel booking" button: status becomes `cancelled`, the table is free again
- [ ] Empty state: a friendly message if there are no bookings

## Phase 7 — Polish for older guests
- [ ] Check that all buttons are at least 56 px high with 18 pt text
- [ ] Check the whole flow from the user flow diagram, start to end, on a phone

Later (not planned yet): online payment, reviews, loyalty points.
