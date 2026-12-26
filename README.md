# CI/CD template

Shared deploy workflows. A project calls one with a few lines, and a fix made here reaches every project.

| Workflow | What it does |
|---|---|
| [`aws.yml`](.github/workflows/aws.yml) | Signs in to AWS without stored keys and runs your deploy command |
| [`gcp.yml`](.github/workflows/gcp.yml) | Signs in to Google Cloud without stored keys and deploys a folder to Cloud Run |
| [`vps.yml`](.github/workflows/vps.yml) | Builds your images, pushes them to ghcr.io and runs `docker compose up` on your server |
| [`play.yml`](.github/workflows/play.yml) | Tests a Flutter app, signs the app bundle and sends it to Google Play |
| [`play-signing.yml`](.github/workflows/play-signing.yml) | Adds the key that Google Play signs your app with to Firebase, for "Sign in with Google" |
| [`cloudflare.yml`](.github/workflows/cloudflare.yml) | Deploys a Cloudflare Worker with `wrangler` |

**This repository should be public.** It holds no secrets, and public projects cannot call a private one. If it stays
private, only your private projects can use it, after **Settings → Actions → General → Access → Accessible from
repositories owned by 'thatwasmiu' user**.

## New project

1. Copy the example for your target (below) to `.github/workflows/deploy.yml` in the project.
2. Do the one-time setup under that example.
3. Push to `main`.

To test before a deploy, add your own `test` job to that file and `needs: test` to the `deploy` job.

Every example also takes `path: some/folder` under `with:` when the app is not at the top of the repository.

## Secrets

Each project needs its own: GitHub has no secrets shared by all repositories of a personal account. Add them under
**Settings → Secrets and variables → Actions** as repository secrets (environment secrets do not work in private
repositories on GitHub Free), or with the [GitHub CLI](https://cli.github.com). One-line secrets can go in together,
from a file of `NAME=value` lines that you keep outside the project:

```powershell
gh secret set -R thatwasmiu/my-app -f secrets.env
```

For a whole file (PowerShell has no `<`, so go through `cmd`):

```powershell
cmd /c "gh secret set VPS_SSH_KEY -R thatwasmiu/my-app < deploy_key"
```

**A file that the app needs but git does not have**, such as `config/prod.json`: put its content in the secret `CONFIG`
and say where it goes. This works for every target except the VPS, where `CONFIG` is always the `.env`.

```yaml
    with:
      config-file: config/prod.json
    secrets:
      CONFIG: ${{ secrets.CONFIG }}
```

## AWS

```yaml
name: Deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    uses: thatwasmiu/ci-cd-template/.github/workflows/aws.yml@v1
    permissions:
      contents: read
      id-token: write
    with:
      role: ${{ vars.AWS_DEPLOY_ROLE_ARN }}
      region: ap-southeast-1
      run: |
        npm ci
        npx cdk deploy --all --require-approval never
```

1. Once per AWS account, let it trust GitHub:

   ```powershell
   aws iam create-open-id-connect-provider --url https://token.actions.githubusercontent.com --client-id-list sts.amazonaws.com
   ```

2. Save this as `trust.json`. `gh api repos/thatwasmiu/my-app --jq .id` prints `REPO_ID`. A repository made before
   15 July 2026 sends `repo:thatwasmiu/my-app:environment:production` instead.

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": { "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com" },
         "Action": "sts:AssumeRoleWithWebIdentity",
         "Condition": {
           "StringEquals": {
             "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
             "token.actions.githubusercontent.com:sub": "repo:thatwasmiu@57575930/my-app@REPO_ID:environment:production"
           }
         }
       }
     ]
   }
   ```

3. Save what the role may do as `policy.json`. This is all that CDK needs; for other tools, allow only what your
   command touches.

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       { "Effect": "Allow", "Action": "sts:AssumeRole", "Resource": "arn:aws:iam::ACCOUNT_ID:role/cdk-hnb659fds-*" }
     ]
   }
   ```

4. Make the role, and add the ARN that the first command prints as the repository **variable** `AWS_DEPLOY_ROLE_ARN`:

   ```powershell
   aws iam create-role --role-name my-app-deploy --assume-role-policy-document file://trust.json --query Role.Arn --output text
   aws iam put-role-policy --role-name my-app-deploy --policy-name deploy --policy-document file://policy.json
   ```

`Not authorized to perform sts:AssumeRoleWithWebIdentity` means that `sub` in `trust.json` is not what GitHub sent.
This shows what it sent:

```powershell
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=AssumeRoleWithWebIdentity --max-results 3 --query "Events[].Username"
```

## Google Cloud

```yaml
name: Deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    uses: thatwasmiu/ci-cd-template/.github/workflows/gcp.yml@v1
    permissions:
      contents: read
      id-token: write
    with:
      identity-provider: ${{ vars.GCP_WIF_PROVIDER }}
      service-account: ${{ vars.GCP_DEPLOY_SA }}
      project: my-project
      region: asia-southeast1
      service: my-app
      flags: --allow-unauthenticated --max-instances 2
```

Run this once in [Cloud Shell](https://shell.cloud.google.com), with your project (billing on) and repository in the
first two lines. If a new project answers `PERMISSION_DENIED`, wait a minute and repeat that command.

```bash
PROJECT=my-project
REPO=thatwasmiu/my-app

gcloud config set project "$PROJECT"
gcloud services enable run.googleapis.com cloudbuild.googleapis.com artifactregistry.googleapis.com \
  iam.googleapis.com iamcredentials.googleapis.com sts.googleapis.com
NUMBER=$(gcloud projects describe "$PROJECT" --format='value(projectNumber)')
SA=github-deploy@$PROJECT.iam.gserviceaccount.com
DEFAULT=$NUMBER-compute@developer.gserviceaccount.com

# The account that deploys. It has no key.
gcloud iam service-accounts create github-deploy
for role in run.admin run.sourceDeveloper serviceusage.serviceUsageConsumer; do
  gcloud projects add-iam-policy-binding "$PROJECT" --member="serviceAccount:$SA" --role="roles/$role" --condition=None
done

# Google's default account builds the image and runs the service.
gcloud projects add-iam-policy-binding "$PROJECT" --member="serviceAccount:$DEFAULT" --role=roles/run.builder --condition=None
gcloud iam service-accounts add-iam-policy-binding "$DEFAULT" --member="serviceAccount:$SA" --role=roles/iam.serviceAccountUser

# Trust GitHub, for this repository only.
gcloud iam workload-identity-pools create github --location=global
gcloud iam workload-identity-pools providers create-oidc github --location=global --workload-identity-pool=github \
  --issuer-uri=https://token.actions.githubusercontent.com \
  --attribute-mapping=google.subject=assertion.sub,attribute.repository=assertion.repository \
  --attribute-condition="assertion.repository_owner_id == '57575930' && assertion.repository == '$REPO' && assertion.environment == 'production'"
gcloud iam service-accounts add-iam-policy-binding "$SA" --role=roles/iam.workloadIdentityUser \
  --member="principalSet://iam.googleapis.com/projects/$NUMBER/locations/global/workloadIdentityPools/github/attribute.repository/$REPO"

echo "GCP_WIF_PROVIDER=projects/$NUMBER/locations/global/workloadIdentityPools/github/providers/github"
echo "GCP_DEPLOY_SA=$SA"
```

Add the two values that it prints as repository **variables** (they are not secret).

For environment variables, use `config-file: .env` with the `CONFIG` secret, and add `--env-vars-file .env` to `flags`.

## VPS

```yaml
name: Deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    uses: thatwasmiu/ci-cd-template/.github/workflows/vps.yml@v1
    permissions:
      contents: read
      packages: write
    secrets:
      VPS_HOST: ${{ secrets.VPS_HOST }}
      VPS_SSH_KEY: ${{ secrets.VPS_SSH_KEY }}
      VPS_KNOWN_HOSTS: ${{ secrets.VPS_KNOWN_HOSTS }}
      CONFIG: ${{ secrets.CONFIG }}
```

It signs in as `root` and uses the folder `~/my-app`, named after the repository. Under `with:`, `user:` and `dir:`
change that.

1. The project needs a `compose.yml`. Give every service that you build both `build` and `image`:

   ```yaml
   services:
     app:
       build: .
       image: ghcr.io/thatwasmiu/my-app:latest # lower case only
       env_file: .env
       restart: unless-stopped
       ports: ["127.0.0.1:3000:3000"]
       healthcheck: # the deploy waits for this; without one, it only sees that the container started
         # Use a command that your image has: Alpine images have wget.
         test: ["CMD", "wget", "-qO-", "http://127.0.0.1:3000/"]
   ```

   A service that does one job and stops, such as a migration, must be one that another service waits for with
   `condition: service_completed_successfully`. Otherwise the deploy counts its exit as a failure.

2. The server needs Docker with the compose plugin. HTTPS and the web server in front of the app stay yours to set up.

3. Make a key without a passphrase, and add the line in `deploy_key.pub` to `~/.ssh/authorized_keys` on the server:

   ```powershell
   ssh-keygen -t ed25519 -f deploy_key
   ```

4. Add the secrets:

   | Secret | Value |
   |---|---|
   | `VPS_HOST` | Address of the server |
   | `VPS_SSH_KEY` | The whole file `deploy_key` |
   | `VPS_KNOWN_HOSTS` | What `ssh-keyscan -t ed25519 <address>` prints |
   | `CONFIG` | The whole `.env`. It replaces the one on the server on every deploy. Leave it out if there is none |

To go back to an older version: **Actions**, open that version's run, **Re-run all jobs**.

## Google Play

```yaml
name: Play release
on:
  workflow_dispatch:
  push:
    tags: ["v*"]
jobs:
  release:
    uses: thatwasmiu/ci-cd-template/.github/workflows/play.yml@v1
    with:
      package: com.example.app
      flutter: 3.47.9
    secrets:
      ANDROID_UPLOAD_KEYSTORE_BASE64: ${{ secrets.ANDROID_UPLOAD_KEYSTORE_BASE64 }}
      ANDROID_UPLOAD_KEYSTORE_PASSWORD: ${{ secrets.ANDROID_UPLOAD_KEYSTORE_PASSWORD }}
      PLAY_SERVICE_ACCOUNT_JSON: ${{ secrets.PLAY_SERVICE_ACCOUNT_JSON }}
```

It sends to internal testers; `track:` changes that. A tag `v1.2.0` sets the version name, and version codes rise by
themselves. Flavors and defines go in `args:`, for example `--flavor prod --dart-define-from-file=config/prod.json`.
`build.gradle` needs no signing setup.

1. Make the upload key. Keep the file and its password in a safe place outside the project, with a copy:

   ```powershell
   keytool -genkeypair -keystore upload.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000
   ```

2. Add the password as `ANDROID_UPLOAD_KEYSTORE_PASSWORD`, and this text as `ANDROID_UPLOAD_KEYSTORE_BASE64`:

   ```powershell
   [Convert]::ToBase64String([IO.File]::ReadAllBytes("$PWD\upload.jks")) | Set-Clipboard
   ```

3. Google takes the first bundle only by hand. Run the workflow, download the bundle from the run's **Artifacts**, and
   upload it in the Play Console under **Test and release → Testing → Internal testing**.

4. For the uploads after that, make a service account:
   1. In a Google Cloud project, enable **Google Play Android Developer API**, make a service account without roles,
      and make a JSON key for it.
   2. In the Play Console, **Users and permissions → Invite new users**: its email, with **Release to testing tracks**
      and **View app information** for this app.
   3. Add the content of the JSON file as `PLAY_SERVICE_ACCOUNT_JSON`, then delete the file.

Until Google has reviewed a new app, it takes draft releases only. The workflow then sends a draft, and you roll it out
in the Play Console.

## Google sign-in on Android

"Sign in with Google" answers only apps signed with a key that Firebase knows, and Google Play signs your app with a key
of its own. This reads that key's SHA-1 from Play and adds it to Firebase if it is missing.

Google also needs an **Android OAuth client** for the key, and has no stable API that makes one. Firebase may not make it
for a key that comes in over its API, as here. So the run checks for it, and **fails with the steps to make it by hand** if it
is missing. Do that once per app, then run it again to see that everything is there. The key stays the same, so that is
all.

```yaml
name: Play signing key
on:
  workflow_dispatch:
    inputs:
      dry-run:
        description: Only show what is missing
        type: boolean
        default: false
jobs:
  add:
    uses: thatwasmiu/ci-cd-template/.github/workflows/play-signing.yml@v1
    with:
      package: com.example.app
      firebase-project: ${{ vars.FIREBASE_PROJECT_ID }}
      dry-run: ${{ inputs.dry-run }}
    secrets:
      PLAY_SERVICE_ACCOUNT_JSON: ${{ secrets.PLAY_SERVICE_ACCOUNT_JSON }}
```

The app needs a release on the internal track (`track:` changes that) and must be in the Firebase project already.

1. Set up **Google Play** above. This uses the same service account.

2. Let that account add keys in your Firebase project, and nothing else there. Run this once in
   [Cloud Shell](https://shell.cloud.google.com), with your values in the first two lines. The account's email is
   `client_email` in its JSON file, or under **Users and permissions** in the Play Console.

   ```bash
   PROJECT=my-firebase-project
   SA=github-play@my-play-project.iam.gserviceaccount.com

   # Google counts the calls against the account's own project, so the API must be on there.
   HOME_PROJECT=${SA#*@}
   gcloud services enable firebase.googleapis.com --project "${HOME_PROJECT%%.*}"
   gcloud iam roles create playSigningKey --project "$PROJECT" --title "Play signing key" \
     --permissions firebase.clients.get,firebase.clients.list,firebase.clients.update,clientauthconfig.clients.create
   gcloud projects add-iam-policy-binding "$PROJECT" --member="serviceAccount:$SA" \
     --role="projects/$PROJECT/roles/playSigningKey" --condition=None
   ```

3. Add the Firebase project id as the repository **variable** `FIREBASE_PROJECT_ID` (it is not secret).

If Terraform makes the Firebase app, its next apply takes the key out again, unless its `google_firebase_android_app` has
`lifecycle { ignore_changes = [sha1_hashes] }`.

## Cloudflare Workers

```yaml
name: Deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    uses: thatwasmiu/ci-cd-template/.github/workflows/cloudflare.yml@v1
    with:
      path: worker
    secrets:
      CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
```

1. In the Cloudflare dashboard, **My Profile → API Tokens → Create Token → Edit Cloudflare Workers**. Add the token as
   `CLOUDFLARE_API_TOKEN`.
2. If the token can see more than one account, put `account_id` in the wrangler config.
3. Set the Worker's own secrets once, with `npx wrangler secret put NAME`. Deploys keep them.

## Change a workflow

Check it, push it, then move the tag. Every project uses the new version on its next run.

```powershell
docker run --rm -v "${PWD}:/repo" -w /repo rhysd/actionlint:latest
git push origin main
git tag -f v1
git push -f origin v1
```

To try a change on one project first, call it with `@main` there. For a change that breaks existing callers, make a new
tag `v2` and move the projects over one by one.
