# Swasthya Setu

Remote patient monitoring and appointment management using React, Express, MongoDB and Socket.IO.

## Upgrade status

This branch is undergoing an AWS-free migration. It is not production-ready. Use synthetic data only until authentication, report storage, signaling and access-control tests pass.

## Local development

Use a supported Node.js version compatible with the package lockfiles. Copy backend/.env.example to backend/.env and configure a dedicated development database and a strong random JWT secret. Never commit credentials.

Run in separate terminals:

```sh
cd backend
npm ci
npm run dev
```

```sh
cd frontend
npm ci
npm run dev
```

Use the Vite URL printed in the terminal. The existing relative API configuration uses the frontend proxy. Some existing services still require AWS or Neo4j configuration; report and notification functionality may not work without those services until migration is complete.

## Proposed AWS-free deployment (after migration)

1. Create a dedicated MongoDB Atlas database with least-privilege credentials and restricted network access.
2. Migrate report storage to private GridFS with authenticated ownership checks. Migrate or disable AWS email integration explicitly; remove SSM and AWS SDK dependencies only after all callers are migrated.
3. Build the React frontend and serve it from Express with same-origin API and Socket.IO routes. Configure SPA fallback without intercepting API routes.
4. Connect the upgrade branch to Render or Railway as a Node web service. Configure the build to install both projects with npm ci and build the frontend; start the backend with npm start from its directory. These hosting steps require the preceding code changes.
5. Set secrets in the hosting dashboard, not in Git. Use HTTPS/WSS, platform-assigned PORT, restricted origins, and authenticated socket rooms. Do not expose a separate public backend port.
6. Configure authenticated appointment-specific WebRTC signaling and short-lived TURN credentials.
7. Check /api/health and run authorization, booking, report, prescription and two-device video/audio/chat tests before release.

Free hosting may sleep and is unsuitable for continuous clinical monitoring. Do not use real patient data without appropriate privacy, security, retention, backup and regulatory controls.

## Security requirements

- Never make patient reports public or grant blanket cloud permissions.
- Rotate any previously exposed credentials and review Git history.
- Verify roles and resource ownership on the server, not just in React.
- Keep simulated vitals separate from real readings and clearly labeled.
- Preserve the original landing page, logo, animation, doctor selection and INR fees.
- Do not remove dependencies or files until references and regression tests have been checked.

## Tests

Run npm test in backend and npm run build and npm run lint in frontend. A successful build alone does not establish security or working video consultations.
