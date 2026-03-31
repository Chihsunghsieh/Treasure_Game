Deploy the local project to Vercel and return the live URL:

1. Check if Vercel CLI is installed: run `vercel --version`. If not found, run `npm install -g vercel`.

2. Check login status: run `vercel whoami 2>&1`. If it returns an error about invalid token or not logged in, tell the user to run `vercel login` in their terminal (it opens a browser for authentication), and wait for them to confirm they are logged in before continuing.

3. Build the project: run `npm run build`. Stop and report any errors.

4. Deploy to production: run `vercel --prod`. Capture the output.

5. Extract and report the production URL (the `https://*.vercel.app` line) so the user can open it in a browser.

Do not modify any source files.
