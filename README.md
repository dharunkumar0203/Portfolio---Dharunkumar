# Personal Portfolio Website

A personal portfolio website built with **HTML, CSS, and JavaScript**. It presents my profile, skills, projects, and contact information. The site connects to **Firebase Cloud Firestore**, a NoSQL database, through the Firebase JavaScript SDK, and is deployed on **Vercel**.

## Technology Stack

- **Visual Studio Code** — development environment
- **HTML** — page structure
- **CSS** — styling and responsive layout
- **JavaScript** — interactions and application logic
- **Firebase JavaScript SDK** — connects the website to Firebase
- **Cloud Firestore** — NoSQL database for website data
- **Vercel** — hosting and deployment

## How It Works

```text
Website (HTML, CSS, JavaScript)
              ↓
     Firebase JavaScript SDK
              ↓
       Cloud Firestore

       Website hosting: Vercel
```

The browser runs the website's HTML, CSS, and JavaScript. JavaScript uses the Firebase SDK to communicate with Cloud Firestore. Vercel serves the website to visitors.

## Getting Started

1. Clone or download this project to your computer.
2. Open the project folder in Visual Studio Code.
3. Open the website files, such as `index.html`, in your browser or use a local development server.
4. Create a Firebase project in the [Firebase Console](https://console.firebase.google.com/), enable Cloud Firestore, and register a web app.
5. Add your Firebase web app configuration to the project and initialize the Firebase SDK in your JavaScript.
6. Set Firestore security rules that allow only the access your site needs. Do not put private server credentials in browser code.
7. Push the project to a Git repository and import it into Vercel, or deploy it using the Vercel CLI.

## Deployment

Deploy the project with Vercel. For a static HTML/CSS/JavaScript website, configure the project so Vercel serves the folder containing `index.html`. After deployment, Vercel provides a public URL for the portfolio.

## Customization

Update the page content, styles, and JavaScript to add your own introduction, skills, project cards, and contact details. Connect Firestore only for the content or features that need stored data.

## Project Status

This README describes the planned technology stack and setup. Update the steps and project details as the portfolio implementation grows.
