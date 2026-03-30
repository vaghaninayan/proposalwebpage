# Will You Marry Me? Proposal Webpage

A beautiful, interactive proposal webpage built with HTML, CSS, and JavaScript. 

## Features
- ✨ **Animated Design**: Engaging gradient backgrounds and floating particles.
- 📸 **Personalized Photos**: A circular photo frame that cycles through memories as the user progresses.
- 💌 **Interactive Elements**: A dynamic story revealed with every click of the "Yes" button.
- 📧 **Email Notifications**: Instantly sends an email when the "Yes" or "No" button is clicked (using FormSubmit).
- 💔 **Alternate Ending**: A dedicated redirection page if the "No" button is clicked.

## Setup
To run this project locally, simply open `proposal.html` (or `index.html`) in your browser. 
To deploy, upload the `.html` files (and the corresponding images) to a hosting service like Netlify, Vercel, or GitHub Pages.

## Note on Email Notifications
This project uses **[FormSubmit](https://formsubmit.co/)** for background email notifications. To use it:
1. Replace `YOUR_EMAIL@gmail.com` in the `fetch` strings in `proposal.html` with your actual email address.
2. The very first time a button is clicked, FormSubmit will send an activation link to your email. You MUST click this activation link (check your Spam/Junk folder!).
3. After activation, it will work silently in the background for all future clicks.
