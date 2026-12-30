# Technical Documentation
## Nagrik Bodh – Daily Civic Awareness Platform

**Version:** 2.0 | **Architecture:** React SPA + Express REST API + MongoDB

## 1. System summary
Nagrik Bodh is a responsive civic-information platform. The frontend renders public explainers and citizen/admin workflows. The backend exposes REST endpoints, verifies signed-in users and persists users and updates in MongoDB. The content is human-entered; the application does not scrape or automatically certify government notices.

## 2. Technology stack
| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React 18, Vite, React Router | Pages, navigation and client interactions |
| Styling | CSS3 | Responsive visual system and mobile layouts |
| Icons | lucide-react | Consistent interface icons |
| HTTP | Axios | Frontend-to-API requests |
| Backend | Node.js, Express | REST API and business rules |
| Database | MongoDB, Mongoose | User and civic-update persistence |
| Authentication | JWT, bcryptjs | Session token and password hashing |
| Scheduler | node-cron + scheduledFor field | Periodic scheduler check; API gates future content |

## 3. Folder structure
```text
NagrikBodh/
├── index.html
├── package.json
├── vite.config.js
├── .env.example
├── README.md
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── api.js
│   ├── data.js
│   └── styles.css
├── server/
│   └── index.js
└── docs/
    ├── PRD.md
    └── TECHNICAL_DOCUMENTATION.md
```

## 4. Main frontend routes
| Route | Purpose | Access |
|---|---|---|
| `/` | Landing page and latest explainers | Public |
| `/explore` | Search and category filters | Public |
| `/update/:id` | Full civic explainer and source link | Public |
| `/saved` | Saved reading list | Signed-in UI / local guest list |
| `/about` | Platform purpose, disclaimer and reference portals | Public |
| `/login` | Registration and sign-in | Public |
| `/admin` | Content management dashboard | Admin role |

## 5. Data model
### User
- `name`: display name.
- `email`: unique, lower-case email address.
- `passwordHash`: bcrypt hash; plaintext passwords are not stored.
- `role`: `citizen` or `admin`.
- `savedUpdates`: saved update identifiers.
- Mongoose timestamps: `createdAt`, `updatedAt`.

### Update
- `title`, `department`, `category`, `type`.
- `summary`, `who`, `what`, `when`, `how`.
- `eligibility`, `benefits`, `deadline`.
- `urgency`: `normal` or `high`.
- `sourceName`, `sourceUrl`, `verified`.
- `publishedAt`, optional `scheduledFor`.
- Mongoose timestamps.

## 6. REST API
| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/health` | Public | API health check |
| POST | `/api/auth/register` | Public | Create citizen account |
| POST | `/api/auth/login` | Public | Authenticate account |
| GET | `/api/updates` | Public | List updates eligible for public display |
| GET | `/api/updates/:id` | Public | Fetch one update |
| POST | `/api/updates` | Admin | Create update |
| PUT | `/api/updates/:id` | Admin | Edit update |
| DELETE | `/api/updates/:id` | Admin | Delete update |
| GET | `/api/me` | Authenticated | Get current account profile |
| PUT | `/api/me/saved` | Authenticated | Store saved update IDs |

All protected endpoints expect `Authorization: Bearer <JWT>`.

## 7. Authentication and security
- Passwords are hashed with bcrypt before storage.
- JWT tokens have a finite expiry and are checked by authentication middleware.
- Admin write endpoints require both a valid token and `role === 'admin'`.
- MongoDB URI, JWT secret, CORS client URL and initial admin credentials are environment variables.
- Production deployment must use HTTPS, strong unique secrets, a restricted CORS origin, database access controls and backups.
- Before a public launch, add rate limiting, strict request schema validation, security headers, audit logs, monitoring and a reviewed account-recovery process.

## 8. Scheduled publishing
The admin form accepts an optional date/time. A future `scheduledFor` value causes the public list endpoint to withhold that update until the time has passed. The periodic cron task checks due items for operational visibility. The database query is the actual visibility gate; cron is not a notification service. Time-zone handling should be confirmed during deployment and admin training.

## 9. Content verification and trust
There is no automated connection to MyGov, PIB or other government systems in this build. Admins must inspect the linked original notice, verify the issuing department, dates, eligibility and implementation details, and only then mark an item verified. Sample data is unverified demonstration content. The platform must not imply government ownership or present demo examples as live alerts.

## 10. Local setup
1. Install Node.js 18+ and MongoDB Community Server, or create a MongoDB Atlas database.
2. Extract the ZIP and open the `NagrikBodh` folder in VS Code.
3. Run `npm install`.
4. Copy `.env.example` to `.env` and configure the values.
5. Start MongoDB.
6. Run `npm run dev`.
7. Open `http://localhost:5173`.

The Vite client uses port `5173`; the Express API uses port `5000` by default.

## 11. Environment variables
| Variable | Purpose |
|---|---|
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` | Strong random JWT signing secret |
| `CLIENT_URL` | Allowed frontend origin for CORS |
| `PORT` | API port (default 5000) |
| `ADMIN_NAME` | Initial administrator display name |
| `ADMIN_EMAIL` | Initial administrator email |
| `ADMIN_PASSWORD` | Initial administrator password; replace before deployment |
| `VITE_API_URL` | Optional API base URL for deployed frontend |

Never commit `.env` or publish credentials.

## 12. Build and deployment
- Run `npm run build` to create the frontend production bundle in `dist/`.
- Deploy the API to a Node-compatible host and configure the environment variables.
- Deploy `dist/` to a static host such as Netlify or Vercel.
- Set `VITE_API_URL` to the deployed API base URL before building.
- Configure HTTPS, CORS, database backups and uptime monitoring.
- Change the initial admin password and test citizen/admin access before launch.

## 13. Implemented features and known limitations
### Implemented in this project package
- Responsive homepage, category explorer, search and detailed explainers.
- Official source links and clear unverified/verified status labels.
- Citizen registration/login and guest browsing.
- Save/share interactions.
- Admin content create/edit/delete and verification checkbox.
- Optional scheduled publication field and server-side visibility gate.
- MongoDB models, JWT authentication and REST API.
- PRD and technical documentation.

### Not implemented / future work
- Live official feeds and automatic source verification.
- Email, SMS, push or browser notifications.
- Analytics collection for KPIs.
- Fully synchronised saved updates in the frontend across devices (API endpoint exists; UI currently uses browser storage).
- Multilingual translation, voice output and native mobile apps.
- Direct government application submission or personalised legal/tax advice.

## 14. Testing checklist
- Confirm the homepage and all public routes open on desktop and mobile widths.
- Search and category filters return expected sample entries.
- Open a detail page and verify all explainer sections and source links.
- Save/remove an update and confirm it appears/disappears from Saved.
- Register a citizen and test sign-in/sign-out.
- Confirm a citizen token cannot create, edit or delete content.
- Sign in with the configured admin and test create/edit/delete.
- Schedule an update in the future and confirm it is hidden until due.
- Test invalid source URLs, empty required fields and expired tokens.
- Verify all real content manually against its current official source before public release.
