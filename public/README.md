# SAYINT-RP — игровой форум

A dark-themed gaming forum. Visitors can browse posts and download attachments; only the configured admin can sign in, publish posts, upload files, and delete posts.

## Deploy with GitHub + Render

1. Create a new **private or public** GitHub repository.
2. Upload the contents of this folder to the repository (not the ZIP file itself).
3. In Render, choose **New → Blueprint**, connect your GitHub repository, and deploy using `render.yaml`.
4. In Render's Environment settings, set:
   - `ADMIN_EMAIL` = `romanbugakin@gmail.com`
   - `ADMIN_PASSWORD` = a new, strong, unique password (do not reuse a password shared in chat).
5. Render generates `SESSION_SECRET` automatically from `render.yaml`.
6. The persistent disk is mounted at `/var/data`, so SQLite data and uploaded files survive redeploys.

## Run locally

Requires Node.js 20+.

```bash
npm install
cp .env.example .env
```

Edit `.env`: set a unique `SESSION_SECRET` and a new admin password, then:

```bash
npm start
```

Open http://localhost:3000.

## Security notes

- Never commit `.env`, passwords, session secrets, database files, or uploaded files to GitHub.
- Admin credentials are read from server environment variables and are never sent to the browser.
- Login is rate-limited and uses bcrypt password verification.
- Uploads are restricted by file size and allowed extensions. Only admins can upload.
- For a public production forum, use a unique strong admin password and keep Render dependencies updated.
- Render's free web services may not provide persistent disks; this Blueprint uses a paid Starter web service plus a persistent disk to preserve uploads and posts.
