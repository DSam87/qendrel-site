# Qendrel

Qendrel's digital growth agency website runs on the Next.js App Router. The primary URL is https://www.qendrel.com and the business email is sam@qendrel.com.

## Run locally

Use Node.js 22 LTS and npm. Internet access is required for installing packages and downloading Inter during the initial Next.js build.

```powershell
npm ci
npm run dev
```

Open http://localhost:3000.

```powershell
npm run lint
npm run build
npm run typecheck
npm test
npm audit
npm audit --omit=dev
```

## Production configuration

- Point both Qendrel hostnames at the site and use `www.qendrel.com` as the primary hostname.
- Verify `notifications.qendrel.com` in Resend. Set `CONTACT_FROM_EMAIL` to a sender address on that domain, such as `hello@notifications.qendrel.com`, and `CONTACT_EMAIL` to `sam@qendrel.com`. Configure `RESEND_API_KEY` server-side.
- Restrict the production Cloudflare Turnstile widget to `qendrel.com` and `www.qendrel.com`. Set `NEXT_PUBLIC_TURNSTILE_SITE_KEY` at build time and `TURNSTILE_SECRET_KEY` server-side. See [the environment template](.env.example).
- Replace the three guides in `public/resources/` with Qendrel exports before launch. Update their embedded wordmarks, document metadata, website URLs, and email links. The homepage download uses `website-checklist.pdf`.
