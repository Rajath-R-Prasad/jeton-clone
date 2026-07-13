# Jeton Clone

Welcome to the **Jeton Clone** repository! This is our first internship task, where we will collaborate to build a clone of [Jeton.com](https://jeton.com).

This project will be  built using **React, Vite, and Tailwind CSS**.

## 🚀 Getting Started

Follow these steps to set up the project on your local machine.

### 1. Clone the Repository
Open your terminal and run the following command to clone the repository:
```bash
git clone https://github.com/Rajath-R-Prasad/jeton-clone.git
```

### 2. Navigate to the Project Directory
```bash
cd jeton-clone
```

### 3. Install Dependencies
Make sure you have Node.js installed. Then, run:
```bash
npm install
```

### 4. Run the Development Server
Start the app locally to see it in action:
```bash
npm run dev
```
This will start the Vite development server. Open the URL provided in your terminal (usually `http://localhost:5173`) in your browser.

---

##  Branching Strategy & Workflow

Since we are a team of 5-6 people working in the same repository, it's crucial to follow a proper Git workflow to avoid conflicts.

### 1. Always Pull the Latest Changes
Before creating a new branch or starting new work, make sure your `main` branch is up to date:
```bash
git checkout main
git pull origin main
```

### 2. Create Your Own Branch
Never work directly on the `main` branch. Create a new branch for the feature or bug you are working on. Use a descriptive name (e.g., `feature/navbar`, `fix/hero-section`):
```bash
git checkout -b feature/your-feature-name
```

### 3. Make Your Changes and Commit
As you work, commit your changes with clear, descriptive messages:
```bash
git add .
git commit -m "Add responsive navbar component"
```

### 4. Push Your Branch and Open a Pull Request (PR)
When your feature is complete, push your branch to GitHub:
```bash
git push origin feature/your-feature-name
```
Then, go to the repository on GitHub and click **Compare & pull request** to create a PR. Have at least one team member review your code before merging it into `main`.

---

##  Tech Stack
- **Framework:** React + Vite
- **Styling:** Tailwind CSS

