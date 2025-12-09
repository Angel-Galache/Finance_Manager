# How to Run the Finance Manager - Simple Instructions 🎈

This guide will help you run the finance manager step by step, explained in the simplest way possible!

---

## What You Need First (Prerequisites)

Before we start, you need to have these things installed on your computer:

1. **Node.js** - This is like a helper that lets your computer understand and run the code
   - Think of it like having a translator that speaks "computer language"
   - You can download it from: https://nodejs.org/
   - When you install it, it also gives you something called "npm" (we'll use this later!)

2. **MySQL** - This is where we store all your money information (like a digital piggy bank)
   - Make sure MySQL is running on your computer
   - It should have a database called "finance"
   - The password should be: `julpamdesfia`

3. **A Code Editor** - Like VS Code, to see and edit the code files

---

## Step-by-Step Instructions

### Step 1: Open the Project Folder 📁

1. Open your computer's file explorer
2. Go to the folder where you saved this project (it's called "finance manager")
3. Right-click in that folder and choose "Open in Terminal" or "Open PowerShell here"
   - This opens a black window where you can type commands

**What this does:** We're getting ready to talk to your computer through the terminal!

---

### Step 2: Install All the Tools (Dependencies) 📦

In the terminal window, type this and press Enter:

```bash
npm install
```

**What this does:** 
- This command tells your computer: "Hey! Go get all the special tools and helpers this project needs to work!"
- It's like going shopping for all the ingredients before you cook a meal
- Your computer will download things like Next.js, React, Tailwind CSS, and MySQL connector
- This might take 1-2 minutes, so be patient! ⏳
- You'll see lots of text scrolling by - that's normal!

**What you'll see when it's done:** 
- It will say something like "added 500 packages" or similar
- You'll see a new folder appear called `node_modules` (this is where all the tools are stored)

---

### Step 3: Make Sure Your Database is Ready 🗄️

Before running the app, check that:

1. **MySQL is running** on your computer
   - If you're not sure, try opening MySQL Workbench or check if MySQL service is running

2. **The database exists:**
   - Open MySQL (using MySQL Workbench or command line)
   - Make sure you have a database called `finance`
   - If you don't have it, create it by typing: `CREATE DATABASE finance;`

3. **The password is correct:**
   - The app is looking for password: `julpamdesfia`
   - If your MySQL password is different, you need to change it in the file `lib/db.ts`

**What this does:** 
- The database is like a filing cabinet where we'll store all your transactions
- The app needs to know where to find this filing cabinet and how to unlock it!

---

### Step 4: Start the Application! 🚀

In the same terminal window, type this and press Enter:

```bash
npm run dev
```

**What this does:**
- This tells your computer: "Start the finance manager application!"
- It's like turning on a light switch - the app starts running
- Your computer will start a special "server" (like a waiter in a restaurant that brings you your food)
- The server will be running on your computer, waiting for you to visit it

**What you'll see:**
- You'll see text like: "Ready on http://localhost:3000"
- This means the app is now running!
- **Keep this terminal window open** - if you close it, the app will stop working!

---

### Step 5: Open the App in Your Browser 🌐

1. Open your web browser (Chrome, Firefox, Edge, etc.)
2. In the address bar at the top, type: `http://localhost:3000`
3. Press Enter

**What this does:**
- `localhost` means "this computer" (your own computer)
- `3000` is like a door number - it's the specific door where your app is waiting
- When you visit this address, your browser talks to the app and shows you the finance manager!

**What you should see:**
- A beautiful page with "Finance Manager" at the top
- Three boxes showing: Total Income, Total Expense, and Balance
- A button that says "+ Add Transaction"
- An empty table (because you haven't added any transactions yet!)

---

### Step 6: Use the App! 💰

Now you can:

1. **Add a transaction:**
   - Click the "+ Add Transaction" button
   - Fill in the form (type, category, amount, description, date)
   - Click "Add"
   - Your transaction will appear in the table!

2. **Edit a transaction:**
   - Click "Edit" next to any transaction
   - Change whatever you want
   - Click "Update"

3. **Delete a transaction:**
   - Click "Delete" next to any transaction
   - Confirm that you want to delete it
   - It will disappear!

---

## What Happens Behind the Scenes? (How It Works) 🔍

Let's understand what's happening in simple terms:

### When You Add a Transaction:

1. **You fill out the form** → This is the "frontend" (what you see and interact with)
2. **You click "Add"** → The form sends your information to the "backend" (the server)
3. **The backend receives it** → It talks to the MySQL database
4. **The database saves it** → Your transaction is now stored safely!
5. **The backend sends back a message** → "Success! I saved it!"
6. **The frontend refreshes** → You see your new transaction in the list!

### The Different Parts:

- **Frontend (Next.js + React + Tailwind):** 
  - This is what you see and click on
  - It's like the menu in a restaurant - pretty and easy to use!

- **Backend (Node.js + API Routes):**
  - This is the "brain" that does the work
  - It's like the kitchen in a restaurant - where the actual cooking happens!

- **Database (MySQL):**
  - This is where everything is stored
  - It's like a refrigerator - keeps everything safe and organized!

---

## Troubleshooting (When Things Go Wrong) 🔧

### Problem: "npm: command not found"
**Solution:** You don't have Node.js installed! Go download it from nodejs.org

### Problem: "Cannot connect to database"
**Solution:** 
- Check if MySQL is running
- Check if the database name is "finance"
- Check if the password in `lib/db.ts` matches your MySQL password

### Problem: "Port 3000 is already in use"
**Solution:** 
- Another app is using port 3000
- Close that other app, or change the port by typing: `npm run dev -- -p 3001`
- Then visit `http://localhost:3001` instead

### Problem: The page is blank or shows errors
**Solution:**
- Check the terminal window for error messages
- Make sure you ran `npm install` first
- Make sure the terminal shows "Ready on http://localhost:3000"

---

## Stopping the Application 🛑

When you're done using the app:

1. Go back to the terminal window
2. Press `Ctrl + C` (on Windows) or `Cmd + C` (on Mac)
3. The app will stop running
4. You can close the terminal window

**Remember:** You need to run `npm run dev` again if you want to use the app later!

---

## Summary (The Quick Version) ⚡

1. Open terminal in the project folder
2. Type: `npm install` (wait for it to finish)
3. Make sure MySQL is running with database "finance"
4. Type: `npm run dev`
5. Open browser and go to: `http://localhost:3000`
6. Start adding your transactions!

---

## Need Help? 🤔

If something doesn't work:
- Read the error messages in the terminal - they usually tell you what's wrong!
- Make sure you followed all the steps in order
- Check that MySQL is running and the database exists
- Try closing everything and starting from Step 2 again

Good luck! You've got this! 🎉

