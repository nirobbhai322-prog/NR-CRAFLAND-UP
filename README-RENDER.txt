NR PankajCraft — Render deployment

1. Upload this ZIP's contents to a GitHub repository (do not upload any real account credentials).
2. In Render, choose New > Blueprint and connect that repository.
3. Render reads render.yaml. Set ADMIN_PASSWORD when prompted. Use a long, unique password.
4. Deploy. The web panel uses Gunicorn and the PORT supplied by Render.
5. Open the service URL and sign in with ADMIN_USERNAME (default: admin) and the ADMIN_PASSWORD you supplied.

Important:
- This project writes user/account/state JSON files. render.yaml attaches a persistent disk at /var/data; the disk requires a paid Render web-service plan. Without persistent storage, those files can be lost on redeploy/restart.
- The original accounts.json file was deliberately omitted from this hosting package because it contained account credentials/tokens. Add only accounts you own or are authorized to use through the app after deployment.
- The app's Python syntax was checked. A full runtime test could not be completed in this environment because package downloads/network access were unavailable.
- Hosting the web panel does not guarantee that external game-server TCP/UDP connections will work from Render. Verify the app's permitted network use and the service provider's rules before relying on it.
