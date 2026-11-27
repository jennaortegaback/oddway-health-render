# Oddway Global Pharma Notes

A static publication from Oddway International (Daryaganj, New Delhi), built for hosting as a Render Static Site at `https://oddway-health.onrender.com` (the hostname changes if that service name is taken).

Site files live at the **repository root**. There is no build step. The publish directory is `.`.

## Local preview

```bash
python3 -m http.server 8080 --directory .
```

Open http://127.0.0.1:8080/

## Deploy on Render

Render Static Sites deploy from a Git repo (GitHub, GitLab or Bitbucket) or from a public Git URL. This folder is already a git repository.

1. Push the repo to GitHub (or GitLab / Bitbucket). A public repo can also be pasted as a public Git URL.
2. In the [Render Dashboard](https://dashboard.render.com/), click **New** and choose **Static Site**.
3. Connect the repository, or paste the public Git URL.
4. Set the service name to `oddway-health` if it is free (this becomes `oddway-health.onrender.com`).
5. Leave **Build Command** empty. Set **Publish Directory** to `.`
6. Deploy, then check every page, `/sitemap.xml` and `/robots.txt`.
7. If the service name was taken, update the base URL in `robots.txt`, `sitemap.xml` and the contact form `_next` fallback, then redeploy.
8. Send one test message through the contact form. FormSubmit emails sales@ once to confirm; click the link in that email.

A `render.yaml` Blueprint is included if you prefer to create the service from the file instead of the form.
