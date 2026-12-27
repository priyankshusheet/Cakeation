# Cakeation

A SwiftUI app interface for ordering cupcakes.

## What is in this repository

- Onboarding, log in and sign up screens
- A flavour list with a detail screen for each flavour
- A cart that adds, removes and counts items and totals the price in rupees
- A checkout screen with a typed delivery address and a current location line

## Not implemented yet

- Log in and sign up buttons do not authenticate
- "Place Order" only prints to the console; there is no payment, order tracking or backend
- The cart is kept in memory and is lost when the app closes
- The checkout screen is not linked from the other screens
- `LocationManager`, which the checkout screen uses, is not in the repository

## Running it

The repository holds the Swift sources and the asset catalogue, without an Xcode project.
Create a new SwiftUI app in Xcode, add these files to it, and add a `LocationManager`
class that exposes `currentAddress` before building.
