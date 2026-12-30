# Nagrik Bodh – Daily Civic Awareness Platform

A responsive civic-awareness web application that explains public information in simple language, organises it by category, highlights important dates and links to official sources.

## Project highlights
- Modern responsive React interface with homepage, civic explorer, search and category filters.
- Detailed explainers using **Who / What / When / How**.
- Eligibility, benefits, deadlines, urgency and official-source references.
- Guest browsing, citizen registration/sign-in, saved reading list and sharing.
- Admin dashboard to create, edit, delete, review and schedule content.
- Express REST API, MongoDB/Mongoose models, JWT authentication and bcrypt password hashing.
- Product Requirements Document and detailed Technical Documentation.

## Technology
React 18 · Vite · CSS3 · Node.js · Express · MongoDB · Mongoose · JWT · bcryptjs

## Run locally
1. Install Node.js 18+ and MongoDB (local or Atlas).
2. Open this `NagrikBodh` folder in VS Code.
3. Run `npm install`.
4. Open `.env` and replace `<DB_USERNAME>`, `<DB_PASSWORD>`, and `<CLUSTER_HOST>` in `MONGODB_URI` with your MongoDB Atlas database-user credentials and cluster hostname. Also set a private `JWT_SECRET` and a strong `ADMIN_PASSWORD`.
5. No manual database or collection creation is required: Mongoose creates the `nagrik_bodh` database and the `users` / `updates` collections when the server first writes data.
6. Run `npm run dev`.
7. Visit `http://localhost:5173`.

Frontend: `http://localhost:5173` · Backend: `http://localhost:5000`

## Admin setup
The backend creates the initial admin account from `ADMIN_NAME`, `ADMIN_EMAIL` and `ADMIN_PASSWORD` when the database does not already contain that email. Configure a strong password in `.env` before starting the server. Never publish `.env` or share credentials.

## Build
```bash
npm run build
```

## Important content note
The included civic entries are **illustrative demo explainers** and are marked unverified. They are not live government notifications and do not establish current eligibility or deadlines. Before publishing real updates, an administrator must check the latest original notification on the linked official portal and then mark the entry verified. Nagrik Bodh is an independent awareness project, not a government website or legal/tax advisory service.

## Documentation
- `docs/PRD.md` – product vision, scope, user roles, functional/non-functional requirements, journeys, KPIs and roadmap.
- `docs/TECHNICAL_DOCUMENTATION.md` – architecture, folder structure, data models, API, security, scheduling, setup, deployment, limitations and testing.


## MongoDB Atlas notes
- In Atlas, create a **Database User** and allow your current IP address in Network Access.
- Copy the Node.js driver connection string and use its cluster hostname in `.env`.
- Replace the placeholders; do not keep angle brackets in the final URI.
- The `.env` file is ignored by Git. Never commit it or share its real credentials.
- The initial admin account is created from the `.env` values on first server startup.
