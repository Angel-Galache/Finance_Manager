# Finance Manager

A simple finance manager application built with Next.js, Tailwind CSS, Node.js, and MySQL.

## Features

- **Create** transactions (income/expense)
- **Read** all transactions with summary statistics
- **Update** existing transactions
- **Delete** transactions

## Setup

1. Install dependencies:
```bash
npm install
```

2. Make sure MySQL is running with:
   - Database name: `finance`
   - Port: `3306`
   - Password: `julpamdesfia` (depends on your database prefered password)

3. The database table will be created automatically on first run.

4. Run the development server:
```bash
npm run dev
```

5. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Database Schema

The application uses a `transactions` table with the following structure:
- `id` - Primary key
- `type` - 'income' or 'expense'
- `category` - Transaction category
- `amount` - Transaction amount
- `description` - Optional description
- `date` - Transaction date
- `created_at` - Timestamp
- `updated_at` - Timestamp


