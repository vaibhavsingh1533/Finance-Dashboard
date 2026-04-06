Finance Dashboard
A clean, interactive, and responsive finance dashboard built with React and Vite. This application allows users to track their financial activity, view spending insights, and manage transactions seamlessly.

Key Features: 
Dashboard Overview:
Displays summary cards for:
Total Balance
Total Income
Total Expenses
Shows balance trend over time using a chart
Category-wise spending visualization using charts

Transactions Section:
Displays all transactions in a structured table

Each transaction includes:
Date
Amount
Category
Type (Income / Expense)

Features:
Search transactions by category
Filter by income or expense
Add new transactions (Admin role)
Delete transactions (Admin role)
Role-Based UI:
Viewer: Can only view data
Admin: Can add and delete transactions

Insights Section:
Identifies highest spending category
Shows monthly comparison of expenses
Helps users understand where most money is being spent

 UI & User Experience:
Clean and modern design
Dark mode support
Responsive layout (works on mobile and desktop)
Smooth animations for better interaction

Data Persistence:
Uses localStorage to store transactions
Data remains saved even after page refresh

Export Feature:
Users can export transaction data as a CSV file

Tech Stack:
React (Vite) -> for building UI
Tailwind CSS -> for styling
Recharts -> for charts and data visualization
Framer Motion -> for animations
