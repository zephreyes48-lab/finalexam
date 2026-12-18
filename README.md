# Student05 Final Exam Deployment

Static site files are in `public/`. The project targets Firebase project
`proj-05-01` and Apache path `/student05/` on VM `192.168.1.10`.

## Local Firebase deployment

Sign in with a Google account that has Firebase Hosting access to `proj-05-01`,
then run from this directory:

```powershell
firebase deploy --only hosting --project proj-05-01
```

The Firebase URL is `https://proj-05-01.web.app` after the first successful
deployment.

## GitHub Actions secrets

In the `zephreyes48-lab/finalexam` repository, open **Settings > Secrets and
variables > Actions** and add:

| Secret | Value |
| --- | --- |
| `FIREBASE_SERVICE_ACCOUNT_PROJ_05_01` | Service-account JSON authorized to deploy Firebase Hosting to `proj-05-01` |
| `VM_HOST` | `192.168.1.10` |
| `VM_USER` | `student05` |
| `VM_SSH_PORT` | SSH port, usually `22` |
| `VM_SSH_PRIVATE_KEY` | Private SSH key for the `student05` account |
| `VM_KNOWN_HOSTS` | Verified SSH host-key line for the VM |

Never commit or send private keys or service-account JSON in chat.

## Apache VM runner requirement

`192.168.1.10` is a private-network address. A GitHub-hosted runner cannot
reach it directly. Use the existing self-hosted GitHub Actions runner only when it is online and
has Bash, SSH/SCP, `tar`, `curl`, and network access to the VM. Otherwise,
register a runner on a machine in the VM's network.
The VM account must have non-interactive `sudo` access for the Apache
deployment directory and service checks.

On each push to `main`, the workflow deploys `public/` to
`/var/www/html/student05/`, verifies Apache is active, and checks
`http://192.168.1.10/student05/`. Firebase Hosting deploys from the separate
Firebase workflow.
