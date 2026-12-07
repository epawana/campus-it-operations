# Lab Note: Automated Web Deployment Using GitHub Actions & Ubuntu VM

**Author:** Ega Pawana\
**Environment:** Proxmox VE (Ubuntu Server VM), Nginx, GitHub Actions\
**Category:** Infrastructure Automation & Linux Administration

---

## 1. Background & Objective

During day-to-day IT operations, updating web applications manually via SSH (`git pull` and file copying) is repetitive and prone to human error. To better understand modern deployment workflows from a Systems Administrator perspective, I built an isolated sandbox lab to connect a private GitHub repository to an internal Ubuntu virtual machine.

**Primary Goals:**

* Understand the mechanics of Continuous Deployment (CD) using GitHub Actions.
* Deploy updates to an internal Linux VM behind NAT without exposing inbound SSH ports to the public internet.
* Ensure local server configurations (`.env`) and user upload directories remain intact during automated file synchronization.
* Identify the exact access and permission boundaries required between repository administrators and server operators.

---

## 2. Lab Architecture

Instead of pushing files from GitHub to the server over SSH, this setup uses a **pull-based outbound polling model** via a GitHub Self-Hosted Runner:

```text
+-----------------------+         Outbound HTTPS (Polling)        +-----------------------------+
|   GitHub Repository   | <---------------------------------------- |   Proxmox VE (Ubuntu VM)    |
|  (Private Sandbox)    |                                           |                             |
|                       |         Triggers Deployment Job           |  [GitHub Actions Runner]    |
| - index.html          | ----------------------------------------> |         |                   |
| - .github/workflows/  |                                           |         v (rsync --exclude) |
|   deploy.yml          |                                           |  [/var/www/latihan-cicd]    |
+-----------------------+                                           |         |                   |
                                                                    |         v                   |
                                                                    |    [Nginx Web Server]       |
                                                                    +-----------------------------+
```

**Why this approach fits internal infrastructure:**

* **Zero Inbound Firewall Changes:** The Ubuntu VM initiates outbound HTTPS connections to GitHub, eliminating the need for port forwarding or exposing SSH keys in GitHub Secrets.
* **Privilege Isolation:** The runner service executes under a standard non-root Linux user with write permissions scoped strictly to the target web directory.

---

## 3. Implementation Summary

### Phase 1: Ubuntu VM & Web Root Preparation

Provisioned a lightweight Ubuntu Server VM on Proxmox VE and installed the required baseline packages:

```bash
sudo apt update && sudo apt install -y nginx git rsync
```

Created a dedicated web root directory and assigned ownership to the non-root deployment user to prevent permission conflicts during automated runs:

```bash
sudo mkdir -p /var/www/latihan-cicd
sudo chown -R $USER:$USER /var/www/latihan-cicd
```

Updated the Nginx server block (`/etc/nginx/sites-available/default`) to point `root` to `/var/www/latihan-cicd` and reloaded the service.

---

### Phase 2: GitHub Self-Hosted Runner Configuration

Registered the Ubuntu VM as a self-hosted runner under a private test repository (`Settings > Actions > Runners`) and installed it as a persistent `systemd` background service:

```bash
# Executed inside the extracted actions-runner directory
./config.sh --url https://github.com/<username>/<repo-name> --token <registration-token>
sudo ./svc.sh install
sudo ./svc.sh start
```

Verified that the runner status appeared as **Idle** (green) in the GitHub repository settings.

---

### Phase 3: Deployment Workflow (`.github/workflows/deploy.yml`)

Created a workflow file triggered exclusively on commits pushed to the `main` branch:

```yaml
name: Deploy Web to Ubuntu VM

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: self-hosted
    steps:
      - name: Checkout latest code
        uses: actions/checkout@v4

      - name: Sync files safely to Nginx web root
        run: rsync -av --delete --exclude='.env' --exclude='storage/' ./ /var/www/latihan-cicd/
```

---

## 4. Troubleshooting & Verification

### Issue Encountered: `Process completed with exit code 127`

* **Cause:** Initial workflow execution failed because `rsync` was not pre-installed on the minimal Ubuntu Server image (`exit code 127: command not found`).
* **Resolution:** Installed `rsync` via `apt` on the target VM and re-ran the failed workflow job from the GitHub Actions dashboard.

### Safe Synchronization & Exclusion Test

Because `rsync --delete` mirrors the repository state by removing files on the destination that do not exist in Git, I verified that local server files would not be wiped out:

1. Created dummy local files directly on the Ubuntu VM: `.env`, `storage/data.txt`, and an untracked `file-liar.txt`.
2. Committed an update to `index.html` on GitHub to trigger the pipeline.
3. **Result:**
   * `index.html` updated automatically on the Nginx web page.
   * Untracked `file-liar.txt` was cleanly removed by `--delete`.
   * `.env` and `storage/data.txt` remained completely untouched due to the `--exclude` flags.

---

## 5. Security Considerations

Deploying a self-hosted GitHub Actions runner inside an internal network introduces host-level execution risks that require strict isolation controls:

* **Private Repositories Only:** Restrict self-hosted runners strictly to private repositories with trusted collaborators. Never attach a self-hosted runner to public repositories where untrusted external pull requests could execute arbitrary workflow commands inside the internal network.
* **Dedicated Non-Root Service Account:** Run the `systemd` runner daemon under a dedicated, unprivileged non-root Linux user with least-privilege filesystem permissions scoped solely to the deployment target directory (avoiding passwordless `sudo` or broad write permissions).
* **Host Isolation & Secret Protection:** In production environments, separate the runner host from production web servers (or isolate workloads into dedicated VMs/containers) and restrict filesystem permissions on sensitive runtime secrets (such as `.env` files) so deployment jobs cannot unintentionally read, overwrite, or expose production credentials.

---

## 6. Key Operational Takeaways

* **SysAdmin vs. Developer Boundaries:** In a multi-developer environment, automated deployments should only watch a protected primary branch (`main` or `production`). Developers work on feature branches and submit Pull Requests; once reviewed and merged, the pipeline handles server delivery.
* **Prerequisite Access Control:** Implementing self-hosted CI/CD requires both **server-level access** (to install the runner and manage directory ownership) and **repository Admin privileges** (to generate runner tokens and manage secrets). Having only standard contributor access is insufficient to bootstrap the pipeline.
* **Scope Note:** This lab focuses on foundational infrastructure and file-delivery automation rather than complex application build pipelines or automated unit testing.