# Civic Issue Reporting App

A mobile-first React application with multi-step registration and login flow for civic issue reporting.

## Features

- **Multi-step Registration Flow:**
  - Step 1: Username, Email, and Password
  - OTP Verification (6-digit code)
  - Step 2: Full Name, Date of Birth, Gender, Phone Number, and Address

- **Login Page:** Username/Email and Password authentication

- **Form Validation:** Real-time validation with error messages

- **Mobile-First Design:** Clean, responsive UI using Tailwind CSS

- **State Management:** React hooks for managing form data across steps

## Setup Instructions

1. **Install Dependencies:**
   ```bash
   npm install
   ```

2. **Start Development Server:**
   ```bash
   npm start
   ```

3. **Open in Browser:**
   Navigate to `http://localhost:3000`

## Project Structure

```
src/
├── App.js          # Main component with all pages and logic
├── index.js        # React entry point
└── index.css       # Tailwind CSS imports

public/
└── index.html      # HTML template

Configuration files:
├── package.json    # Dependencies and scripts
├── tailwind.config.js
└── postcss.config.js
```

## Usage

1. **Login:** Enter username/email and password
2. **Register:** Click "Create New Account" to start registration
3. **Complete Registration:** Follow the 3-step process:
   - Enter basic info (username, email, password)
   - Verify email with OTP
   - Complete profile with personal details

## Form Validation

- Email format validation
- Password minimum length (6 characters)
- Phone number (10 digits)
- Pincode (6 digits)
- Required field validation
- Password confirmation matching

## Technologies Used

- React 18
- Tailwind CSS
- React Scripts
- PostCSS
- Autoprefixer

## Notes

- All form submissions are placeholder handlers (no backend integration)
- OTP verification is simulated (no actual email sending)
- Form data persists across navigation steps
- Mobile-optimized responsive design

