# oop3 – SwiftCourier

Courier & parcel tracking system (Java OOP project + web UI).

## Run locally with the Java backend

```
./run-web.sh        # or run-web.bat on Windows
```

Opens http://localhost:8080 (demo logins: admin/admin123, agent/agent123, demo/demo123).

## Deploy on Vercel

Vercel can't run the Java server, so the deployed site serves the `web/` folder as a
static site (`vercel.json` -> `outputDirectory: web`) and `web/mock-api.js` provides the
same `/api/*` endpoints inside the browser (data is kept in the browser's localStorage).

1. Push this repo to GitHub.
2. Vercel -> Add New Project -> import the repo. Leave Framework = Other; no build command needed.
3. Deploy.

When the Java server is running, `mock-api.js` detects it and stays out of the way.
