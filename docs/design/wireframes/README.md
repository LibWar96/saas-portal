# Wireframes

Low-fidelity wireframes for sprint 1. Colours only hint at the theme tokens in [`../theme.md`](../theme.md); final spacing and sizes come from the theme.

## Sign in
![Sign in](sign-in.svg)

- Email and password fields with visible labels.
- One primary action. Link to create an account.
- Errors appear as helper text with an icon under the field and in an alert above the button, never only as a red border.

## Register (issue #4)
![Register](register.svg)

- Password rules are shown up front as helper text.
- On success the user is signed in and sent to the dashboard.

## Dashboard shell
![Dashboard shell](dashboard-shell.svg)

- App bar with light/dark toggle and user menu. Side navigation (collapses to a drawer on mobile).
- Customers, Quotes and Invoices are placeholders until sprint 2 and 3.
- The summary cards and empty state show the layout only; the only real data in sprint 1 is the signed-in user from `GET /me`.
