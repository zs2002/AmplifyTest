# AmplifyTest

A minimal static site for testing AWS Amplify Git-based deployment.

## What's in it

| File | Purpose |
| --- | --- |
| `index.html` | The whole site — one page, no framework, no dependencies |
| `amplify.jsonc` | Amplify build settings — explicit no-op `install`/`build` and `output_directory: "."` (see below) |
| `AGENTS.md` | AWS Agent Toolkit rules, scoped to this project |
| `.gitignore` | Keeps Amplify build output (`.amplify/`), `node_modules/`, secrets and local state out of git |

## Why `amplify.jsonc` uses `true` instead of empty commands

An empty `install`/`build` value in `amplify.jsonc` means *"keep whatever is stored on the app"* — it does **not** clear it. The app was created from the console, which stored `npm ci` / `npm run build`, and the first deployment (`o6um88f459`) failed with `BUILD_FAILED` because the repo has no `package.json`. `true` is a command that exists and succeeds with no side effects, so it overrides the stored value.

## Deploy with AWS Amplify

1. Open the AWS Amplify console → **Create app** / **Deploy an app**.
2. Choose **GitHub** as the source and authorise the Amplify GitHub App when prompted.
3. Pick the repository **`zs2002/AmplifyTest`** and the branch **`main`**.
4. Deploy. The production URL will look like `https://main.<app-id>.amplifyapp.com`.

Every later push to `main` redeploys automatically. Other branches deploy as preview URLs.

### Manage it from the CLI

Requires AWS CLI v2 with the `amplifygen3` subcommand and credentials for the account that owns the app.

```bash
aws amplifygen3 app get --app amplifytest
aws amplifygen3 env get --env production
aws amplifygen3 deployment list --app amplifytest --env production
```

If a deployment fails, read `StatusReason` in the deployment list — it carries the failing command and its output.

### Deploy from the CLI instead (optional)

Requires AWS CLI v2 with the `amplifygen3` subcommand and credentials for the target account.

```bash
aws amplifygen3 create --git https://github.com/zs2002/AmplifyTest
aws amplifygen3 deploy --env production
```

- The app already exists in the account (console-created, GitHub-connected, production branch `main`).
  The CLI commands above manage that existing app; `create` is only needed for a brand-new one.

## Notes

- No environment variables or secrets are needed. If any are added later, set them in Amplify
  (`aws amplifygen3 var set NAME value --secret`) rather than in `amplify.jsonc`.
- To skip a deploy for one commit, put `[skip amplify]` in the commit message.
