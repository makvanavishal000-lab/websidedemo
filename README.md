# Daivik Dental Clinic

Responsive React website for Daivik Dental Clinic, built with Vite, React Router, and CSS Modules.

## Run locally

```sh
npm install
npm run dev
```

Create a production bundle with `npm run build`; preview it with `npm run preview`.

## Before launch

- Replace the example phone number, email, clinic address, map location, and social links in `src/components/Footer.jsx` and `src/pages/Contact.jsx` with verified clinic details.
- The appointment form currently provides client-side validation and a local confirmation state only. Connect `src/components/BookingForm.jsx` to the clinic’s booking API or form provider before accepting real appointment requests.
- The page photography and Google Fonts are loaded from external providers and require an internet connection.
