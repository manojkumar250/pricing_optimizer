# PricingOptimizer AI

A responsive, browser-based product pricing calculator website. No XAMPP, PHP or local database server is required.

## Run the website
1. Extract the ZIP file.
2. Open the `PricingOptimizer` folder in Visual Studio Code.
3. Install the **Live Server** extension (or use any static web server).
4. Right-click `index.html` and choose **Open with Live Server**.
5. Register a demo account, log in, and open **Price optimizer** from the dashboard.

You can also open `index.html` directly in a modern browser, although Live Server is recommended.

## Included features
- Responsive landing page
- Demo registration and login
- Dashboard with saved analysis statistics
- Pricing calculator based on target profit margin
- Competitor benchmark comparison when a competitor price is entered
- Rule-based pricing strategy guidance
- Pricing history with delete and clear options
- INR currency formatting

## Pricing formula
Recommended selling price = Cost / (1 - Target margin / 100)

Profit per unit = Recommended selling price - Cost

Markup (%) = (Profit per unit / Cost) × 100

## Important limitations
This is a front-end demonstration project. User accounts and pricing history are stored in the browser's `localStorage` and are not synchronized between devices. This demo stores the password locally in the browser and must not be used for real accounts or sensitive information. For a production deployment, connect a secure backend and authentication/database service such as Firebase or Supabase.

The pricing insight is rule-based; it is not a live AI model and does not fetch real competitor prices. An AI API integration requires a backend so that secret API keys are never exposed in browser JavaScript.

## Project structure
- `index.html` — landing page
- `login.html`, `register.html` — demo authentication
- `dashboard.html` — overview dashboard
- `pricing.html` — pricing calculator
- `history.html` — saved analyses
- `css/style.css` — responsive styling
- `js/` — authentication, calculator and page logic
