# Vercel Deployment

The repository exports its FastAPI app from the root `app.py`, a supported Vercel entrypoint. Vercel routes all requests to the app, which serves both the dashboard and `/api` endpoints. Import the Git repository into Vercel with the repository root as the project root; leave the build command and output directory unset. Vercel installs dependencies from the root `requirements.txt`.

## Environment Variables

Add optional provider credentials in the Vercel project settings as needed:

- `GITHUB_TOKEN` for a higher GitHub API rate limit
- `OPENAI_API_KEY` and `ENABLE_LLM_EXPLANATIONS=true` to enable LLM explanations
- `JSEARCH_API_KEY` and/or `JOOBLE_API_KEY` for live job search
- Telegram credentials only when Telegram integration is used
- `GITHUB_WEBHOOK_SECRET` when configuring authenticated GitHub push webhooks

Vercel automatically sets `VERCEL=1`. In that environment the app defaults to `/tmp/skillpath.sqlite3`, SQLite `DELETE` journal mode, and monitoring disabled. `/tmp` is ephemeral: data may disappear between invocations or deployments, so jobs, repositories, and assessment history are not durable. Do not treat this configuration as a persistent production database.

## Feature Limitations

Vercel functions are request-driven and do not provide the always-on process required by the commit polling monitor. Monitoring defaults off; manual scans and monitor checks remain request-driven. For durable persistence and automatic background reassessment, deploy the existing full FastAPI service on Azure Container Apps or another always-on host with persistent storage, or migrate storage to a managed database and run a separate worker.

## Deploy

1. Push the project to a Git provider connected to Vercel.
2. In Vercel, import the repository and keep the project root at the repository root.
3. Ensure no custom build command or output directory overrides Vercel's FastAPI detection.
4. Configure the optional environment variables above, then deploy.
5. Open the deployed domain and verify `/api/health` returns `"status": "ok"`.