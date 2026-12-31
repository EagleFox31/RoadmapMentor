# Réveil manuel de Render (Worker Cloudflare)

Appelle `GET /health/live` à la demande pour réveiller l'application sur le plan gratuit Render, qui s'endort après ~15 min sans trafic.

La planification (`*/10 * * * *`) a été retirée le 2026-12-31 : le compte Cloudflare gratuit est limité à 5 crons et l'éveil permanent n'est plus nécessaire. Conséquence : les rappels par e-mail du mercredi et du vendredi ne partent que si l'application est éveillée à 10 h (Europe/Paris).

- Worker : `roadmapmentor-keepalive`
- Planification : aucune (`"crons": []`)
- Cible : `https://roadmapmentor.onrender.com/health/live` (pas `/health/ready` : la base n'est pas prête au cold start)

Déployer (compte Cloudflare déjà utilisé pour R2) :

```bash
npx wrangler deploy --config infra/keepalive-worker/wrangler.jsonc
```

Réveil manuel : [https://roadmapmentor-keepalive.lawrynnjennifer.workers.dev/](https://roadmapmentor-keepalive.lawrynnjennifer.workers.dev/)
