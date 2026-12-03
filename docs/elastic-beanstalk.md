# Deploying SkillPath AI to AWS Elastic Beanstalk

SkillPath AI runs on the Elastic Beanstalk Python 3.11 platform. The repository
includes a `Procfile` that starts FastAPI with Uvicorn and an Elastic Beanstalk
configuration that creates a writable SQLite directory outside the deployed
application version.

## Prerequisites

- An AWS account with permissions to create Elastic Beanstalk environments and
  their supporting resources.
- Python 3.11 and Git installed locally.
- The AWS CLI configured with credentials for the target account.
- The Elastic Beanstalk CLI (`eb`):

  ```powershell
  python -m pip install --upgrade awsebcli
  ```

## Create and deploy the environment

Run these commands from the repository root in PowerShell, replacing the region
with one supported by your AWS account:

```powershell
eb init -p python-3.11 skillpath-ai --region <aws-region>
eb create skillpath-ai-prod --single
eb deploy
eb open
```

The single-instance environment is intentional: SQLite is local to the
instance, and this application is not configured for shared or multi-instance
database access. The database survives application-version deployments at
`/var/app/data/career_coach.sqlite3`, but it is not backed up and can be lost if
the instance is replaced. Configure a managed shared database and adapt the
storage layer before using multiple instances or requiring durable production
data.

The `eb create` command provisions the environment and may take several minutes.
The deployment package excludes local environments, tests, local data, and
`.env` files. `.ebextensions/01-skillpath.config` sets the database path and
creates its directory with permissions for the Beanstalk application user.

## Configure optional integrations

Set optional credentials as Elastic Beanstalk environment properties, for
example in the AWS console under **Configuration → Updates, monitoring, and
logging → Software → Environment properties**. Never add credentials to
`.ebextensions`, source control, or the deployment archive.

The supported variable names and opt-in behavior are documented in
[`.env.example`](../.env.example). After changing environment properties,
redeploy or restart the environment as prompted by AWS.

## Verify the deployment

Open the health endpoint at:

```text
https://<your-environment-domain>/api/health
```

The dashboard is served at the environment root. To inspect deployment or
startup errors, use `eb health` and `eb logs`.
