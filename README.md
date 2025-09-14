# Table of Contents

* [About the Project](#about-the-project)
  * ["Closed stage/prod" Pattern](#closed-stageprod-pattern)
  * [Image Delivery](#image-delivery)
    * [GitOps Scenario](#gitops-scenario)
    * [Fallback/Manual Scenario](#fallbackmanual-scenario)
* [Structure](#structure)
  * [Main Files and Directories](#main-files-and-directories)
  * [Ansible Scripts](#ansible-scripts)
* [Environment Configurations](#environment-configurations)
  * [ansible/ Structure](#ansible-structure)
    * [roles/](#roles)
      * [Core (GitOps)](#core-gitops)
      * [Auxiliary (manual / fallback)](#auxiliary-manual--fallback)
* [Entry Point: Makefile](#entry-point-makefile)
  * [Available Commands](#available-commands)
  * [Typical Run Scenarios](#typical-run-scenarios)
* [Launch Instructions](#launch-instructions)
  * [Deployment Steps Logic](#deployment-steps-logic)
* [Playbook: Execution Steps](#playbook-execution-steps)
* [Implemented DevSecOps Practices](#implemented-devsecops-practices)
  * [Security Architecture](#security-architecture)
  * [Coverage](#coverage)
    * [Basic Checks](#basic-checks)
    * [Linters and SAST](#linters-and-sast)
    * [Policy-as-Code](#policy-as-code)
    * [Configuration and Secret Security](#configuration-and-secret-security)
      * [Ansible Vault Setup](#ansible-vault-setup)
    * [CI/CD and Infrastructure](#cicd-and-infrastructure)
  * [Result](#result)
  * [Running Checks](#running-checks)
  * [OWASP Top-10 Compliance](#owasp-top-10-compliance)

---

# About the Project

This project is a production-ready automated configuration management setup for the [`health-api`](https://github.com/vikgur/health-api-for-microservice-stack-english-vers) web application using **Ansible** and **GitOps powered by Argo CD**.  
The repository bootstraps a k3s cluster on virtual machines in **Yandex Cloud**, installs system components (ingress, Argo CD, GHCR secrets), and prepares the environment for further management via GitOps.  

Main objectives:  
* full automation of master/worker node installation and configuration;  
* preparing the environment for Argo CD and the GitOps pattern;  
* configuring access to the private GHCR registry;  
* installing the ingress controller;  
* using [Makefile](#entry-point-makefile) and `bash` scripts for reproducible execution of steps;  
* implementing up-to-date [DevSecOps practices](#implemented-devsecops-practices) with optimal coverage;  
* organizing image delivery via the [GitOps scenario](#gitops-scenario).  

![UI](images/argo_cd.png)

## "Closed stage/prod" Pattern

**The project implements a `stage/prod` pattern with isolated workers and GitOps-driven management:**  

- The master node has public access, while workers are fully isolated from the outside world.  
- Ansible bootstrap performs only the initial setup (installing k3s, ingress, Argo CD, GHCR secrets).  
- After that, management is fully delegated to Argo CD: deploying services, rollout strategies (blue/green, canary), and configuration drift control.  
- Separation into `stage` and `prod` guarantees environment parity: all changes are tested on stage before being promoted to production.  

This pattern reflects production-grade systems: security, drift prevention, and reproducibility are ensured by the GitOps approach combined with Argo CD.  

## Image Delivery

### GitOps Scenario

Roles and playbooks in this project follow the primary GitOps scenario:

* Workers remain closed but have outbound access (via Yandex Cloud NAT).  
* Images are pulled directly from GHCR over HTTPS.  
* Access is provided via `imagePullSecrets` (`ghcr-secret`).  
* `images_*` roles are not used (kept only as fallback).  

### Fallback/Manual Scenario

The project also includes basic roles for a Fallback/Manual scenario:

* Workers are completely closed, with no public IPs and no internet access.  
* Images can be built locally using `images_*` roles and transferred as `.tar` files to the nodes.  
* Supports a fully isolated environment.  

> Detailed description of roles and playbooks for the Fallback/Manual scenario can be found in a separate repository: [ansible-manual-health-api](https://github.com/Vikgur/ansible-manual-health-api-english-vers).  

---

# Structure

## Main Files and Directories

* **ansible/** — boilerplate for reproducible cluster setup/update and application deployment across two environments (stage/prod).  
* **.ansible-lint** — ansible-lint configuration: production profile, exceptions, strict rules.  
* **.gitignore** — excludes artifacts (vault keys, logs, tmp files) from Git.  
* **.gitleaks.toml** — gitleaks rules: secret scanning, ignores for encrypted files and artifacts.  
* **.pre-commit-config.yaml** — hooks for automated checks (ansible-lint, yamllint, shellcheck, gitleaks).  
* **.yamllint.yml** — yamllint rules (YAML style and validation).  
* **Makefile** — single entry point: linters, DevSecOps checks, ansible-playbook, bash scripts.  
* **README.md** — project documentation: structure, launch instructions, DevSecOps practices.  

## Ansible Scripts

* **add_ips_to_hosts.sh** — collects node IPs and generates `ansible/inventories/<env>/hosts.yaml`.  
* **sync_to_master.sh** — syncs directories (`ansible/`, `helm/`, `charts/`) to the master node.  
* **run_ansible_on_master.sh** — runs the Ansible playbook from the master node (used in `make deploy`, `make bootstrap-argocd`).  

---

# Environment Configurations

* **ansible/group_vars/prod** — production variables: GHCR access, image tags, deployment parameters.  
* **ansible/group_vars/stage** — exact copy of production for testing in an identical environment.  
* **ansible/group_vars/vault** — encrypted secrets with Ansible Vault (tokens/passwords, etc.).  
* **ansible/inventories/prod** — production cluster inventory (master/workers, connections).  
* **ansible/inventories/stage** — stage cluster inventory.  

## ansible/ Structure

All environment-specific data is placed in group_vars and inventories. Secrets are handled via Ansible Vault.

* `group_vars/` — environment-specific and shared variables.  
  * `prod/`  
    * `ghcr.yaml` — registry/secret parameters, namespace, pull policy.  
    * `version.yaml` — image tags and release version for production deploy.  
  * `stage/`  
    * `ghcr.yaml` — same as prod, but for stage.  
    * `version.yaml` — tags/versions for stage.  
  * `vault/`  
    * `vault.yaml` — encrypted secrets (e.g., GHCR_TOKEN).  
  * `master.yaml` — common master variables (paths/settings independent of environment).  
* `inventories/`  
  * `prod/hosts.yaml` — hosts and connections for production.  
  * `stage/hosts.yaml` — hosts and connections for stage.  
* `roles/` — roles with idempotent logic.  
* **.vault_pass.txt** — file containing the Ansible Vault password (for automatic decryption).  
* **ansible.cfg** — global Ansible configuration (roles path, inventory, ssh settings, retries).  
* **playbook.yaml** — main playbook: calls roles (k3s, docker, deploy, etc.) for installation and deployment.  
* **requirements.yml** — list of external Ansible roles/collections to be installed via `ansible-galaxy`.   

### roles/

#### Core (GitOps):
   * **argocd** — install and bootstrap Argo CD in the cluster.  
   * **common** — base environment setup (packages, ssh, system utilities).  
   * **docker** — install and configure docker/ctr utilities needed for working with images.  
   * **ghcr** — configure access to GitHub Container Registry (secrets, login).  
   * **ingress** — setup ingress-nginx controller and dependencies.  
   * **k3s** — install and configure k3s server/agents, basic checks.  
   * **kubernetes-tools** — utilities for working with the cluster (kubectl, helm, helmfile, etc.).  

**roles/argocd/templates:**

* **argocd-cm.yaml.j2** — base Argo CD ConfigMap (disables anonymous access, enables status badges, disables exec).  
* **argocd-rbac-cm.yaml.j2** — RBAC policies: admin access, readonly as default.  
* **ingress.yaml.j2** — Ingress without TLS (http), used for quick bootstrap or when cert-manager is not ready.  
* **ingress-tls.yaml.j2** — Ingress with TLS (https), used with cert-manager and ClusterIssuer.  

#### Auxiliary (manual / fallback):
   * **deploy** — deploy application via helm/helmfile using VERSION.  
   * **distribute_tar_images** — distribute .tar images to nodes.  
   * **images_copy_to_agents** — copy prepared images from master to workers.  
   * **images_master** — prepare and export images on master.  
   * **import_images_on_agents** — import previously copied images on workers.  
   * **nginx_fix** — fix nginx issues/patches after installation.  

---

# Entry Point: Makefile

The project uses a `Makefile` as a single entry point. All main actions — linters, inventory preparation, sync, and deployment — are run through `make`.

## Available Commands

* `make help` — list available targets.  
* `make lint ENV=stage` — run DevSecOps checks (`ansible-lint`, `yamllint`, `shellcheck`).  
* `make add-ips ENV=stage` — fetch IPs from Yandex Cloud and update `ansible/inventories/stage/hosts.yaml`.  
* `make sync ENV=stage` — sync the `ansible/` directory and helper files to the master node.  
* `make deploy ENV=stage` — connect to the master and run `ansible-playbook` for installation and deployment.  
* `make all ENV=stage` — run the full deployment pipeline: `lint → add-ips → sync → deploy`.  
* `make bootstrap-argocd ENV=stage` — one-time bootstrap of Argo CD (runs only the `argocd` role).  

## Typical Run Scenarios

* **First run** (bootstrap Argo CD on stage):

```bash
make lint ENV=stage
make all  ENV=stage
make bootstrap-argocd ENV=stage
```

* **Repeat run** (any environment):

```bash
make lint ENV=<stage|prod>
make all  ENV=<stage|prod>
```

* **Step-by-step** (example for prod):

```bash
make add-ips ENV=prod && \
make sync    ENV=prod && \
make deploy  ENV=prod
```

> Without `ENV`, targets will not run (protection against accidental deploy).

---

# Launch Instructions

1. Install local dependencies: `ansible`, `ansible-lint`, `yamllint`, `shellcheck`, `pre-commit`, `gitleaks`.

   > Argo CD and other components are installed via playbook, no manual installation needed.

2. [Configure Ansible Vault](#настройка-ansible-vault) (`.vault_pass.txt` with password).

3. Add SSH keys to the cloud (Terraform already did this).

4. Deploy to stage:

```bash
make all ENV=stage
```

5. (one-time) bootstrap Argo CD:

```bash
make bootstrap-argocd ENV=stage
```

6. After validation — deploy to prod:

```bash
make all ENV=prod
```

## Deployment Steps Logic

1. **lint** — code and config checks.
2. **add-ips** — fetch VM IPs and generate inventory.
3. **sync** — sync ansible/ and dependencies to master.
4. **deploy** — run playbook (k3s, ingress, Argo CD, GHCR secrets).

---

# Playbook: Execution Steps

1. **Base setup** — install utilities, packages, and Python module for Kubernetes.
2. **Agents** — provision k3s worker nodes and connect them to the master.
3. **Namespace** — create `health-api` namespace for applications.
4. **Tools** — install Helm, Helmfile, and plugins on the master.
5. **Ingress** — deploy ingress-nginx for external traffic.
6. **Argo CD** — install Argo CD in the `argocd` namespace.
7. **GHCR secrets** — create `ghcr-secret` in `argocd` and `health-api` for private images.
8. **Checks** — verify all nodes are in Ready status.

---

# Implemented DevSecOps Practices

The project is organized around a secure `stage/prod` pattern with closed worker ports; DevSecOps practices are built in as a mandatory control and validation layer.

Required for checks: **ansible-lint**, **yamllint**, **shellcheck**, **pre-commit**, **gitleaks**.

## Access and Security

**Generate bcrypt for Argo CD UI:**

```bash
htpasswd -nbBC 10 admin 'MyStrongPass123' | cut -d: -f2
```

* **admin** — login.
* **MyStrongPass123** — password.
* Output is a bcrypt hash to be inserted into `group_vars/master.yaml`.

Argo CD access will be:

* login: `admin`
* password: `MyStrongPass123`

**Access control:**

* Login/password (`admin` + bcrypt hash)
* IP restriction (Ingress annotations / firewall)

If Ingress is exposed at `argocd.<domain>` and accessible from the internet, the login page will be available to anyone.

## Security Architecture

* **.pre-commit-config.yaml** — hooks for running ansible-lint, yamllint, shellcheck, and gitleaks on every commit.
* **.ansible-lint** — profile and exceptions for strict validation of roles and playbooks.
* **.yamllint.yml** — YAML style and syntax rules (two environments, vault ignored).
* **.gitignore** — excludes artifacts (tar-images, retry files, vault password).
* **.gitleaks.toml** — secret scanning rules, exclusions for encrypted files and binaries.
* **Principles for bash scripts** — standards: shebang `#!/usr/bin/env bash`, `set -Eeuo pipefail`, safe IFS, argument validation, `exit 1` on errors.
* **Makefile** — targets `lint` and `secrets-scan` to run DevSecOps checks with one command.
* **.vault\_pass.txt** + **group\_vars/vault/** — secrets encrypted via Ansible Vault, password stored outside Git.

## Coverage

### Basic Checks

* **yamllint** — unified style and YAML syntax validation.
* **ansible-lint** — role errors, best practices.
  → *Secure SDLC principle*: early error detection.

### Linters and SAST

* **shellcheck** — bash script analysis, protection against common mistakes.
* **ansible-lint** — idempotency check, prohibition of unsafe constructs.
  → Compliance with *OWASP IaC Security* and *CIS Benchmarks*: avoidance of unsafe practices.

### Policy-as-Code

* **ansible-lint** with production profile: ban on unsafe tasks (`command` without `creates`, `shell` without `changed_when`, etc.).
  → *OWASP Top-10*:

  * A5 Security Misconfiguration,
  * A4 Insecure Design.

### Configuration and Secret Security

* **Ansible Vault** — storing tokens and passwords only in encrypted form.

* **.vault\_pass.txt** — password not stored in Git, used only on the server.
  → *OWASP A2 Cryptographic Failures*: secret protection.
  → *OWASP A3 Injection*: exclusion of secrets from code.

* **Gitleaks** — scanning for secrets in code and commits, prevents leaks of access tokens and passwords.
  → *OWASP A2 Cryptographic Failures*: prevention of storing secrets in plaintext.
  → *OWASP A3 Injection*: protection against accidental hardcoded credentials.
  → *OWASP A5 Security Misconfiguration*: no sensitive data in the repository.

#### Ansible Vault Setup

1. Create the file `ansible/group_vars/vault/vault.yaml` with the registry token:

```yaml
vault_ghcr_token: ghp_xxxxxxxxxxxxxxxxxxxxxx
```

2. Encrypt it:

```bash
ansible-vault encrypt ansible/group_vars/vault/vault.yaml
```

3. Verify the file is encrypted — it now looks like:

```
$ANSIBLE_VAULT;1.1;AES256
xxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

4. Create `.vault_pass.txt` in the root of `ansible/` and put the Vault password there.
   This file is used when running the playbook so the password is automatically supplied.

### CI/CD and Infrastructure

* **pre-commit** — ensures linters run locally and in CI. Runs ansible-lint, yamllint, shellcheck, gitleaks on git commit and in CI, blocking errors and secrets from entering the repository.
* **stage/prod separation** — testing on identical environments without impacting production.
  → *OWASP A1 Broken Access Control*: minimal external entry points.
  → *OWASP A5 Security Misconfiguration*: deny by default.

---

## Result

* Key DevSecOps practices implemented for Ansible: linters, SAST, secret scanning, secret management.
* Protection ensured against core OWASP Top-10 categories (*Security Misconfiguration, Insecure Design, Cryptographic Failures, Broken Access Control, Secrets Management*).
* Configuration is reproducible and secure: no secrets or artifacts end up in Git.

---

## Running Checks

All checks are consolidated into commands:

```bash
make lint
make secrets-scan
make lint-security
```
---

## OWASP Top-10 Compliance

Brief mapping of project practices to OWASP Top-10:

* **A1 Broken Access Control** → closed workers, access only via master, stage/prod pattern.
* **A2 Cryptographic Failures** → Ansible Vault for secrets, bcrypt hash for Argo CD password, `.vault_pass.txt` kept outside Git.
* **A3 Injection** → no secrets in code, YAML and bash linters.
* **A4 Insecure Design** → ansible-lint policy (production profile), stage/prod pattern.
* **A5 Security Misconfiguration** → deny by default, closed ports, linters.
* **A6 Vulnerable and Outdated Components** → partially: ansible-lint checks roles, package updates handled manually.
* **A7 Identification and Authentication Failures** → bcrypt for Argo CD UI, GHCR tokens in Vault, no dedicated RBAC for ansible infra.
* **A8 Software and Data Integrity Failures** → pre-commit, image delivery only through master.
* **A9 Security Logging and Monitoring Failures** → partially: centralized logging planned (e.g., Loki).
* **A10 SSRF** → less applicable in Ansible, restrict external `get_url` and control sources.
