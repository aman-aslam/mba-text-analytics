# TextInsight — MBA project

Next.js website with Neon PostgreSQL registration, scrypt password hashing, session cookies, text analysis, admin XLSX export and simulated INR 1 checkout. The checkout is a local simulation, not Razorpay sandbox or a real transaction. Student contact details are placeholders.

## Setup
1. Install Node.js 22 and run npm install.
2. Create a Neon database and copy .env.example to .env.local. Set DATABASE_URL and ADMIN_EMAIL (the email of the designated admin). Register that account before exposing the site publicly to prevent someone else claiming the admin email.
3. Run npm run dev and open http://localhost:3000. Tables are created automatically.
4. For Vercel, import the GitHub repository and set both environment variables. Use the generated free subdomain.
5. Register a synthetic user, log out/in, analyze text, open About and click the email, simulate payment, then sign in as admin and download Excel. Passwords are never exported. Data is stored in PostgreSQL, not directly in an Excel file.

Use synthetic data for academic demonstrations. Before public production use, add email verification, rate limiting and stronger admin provisioning.