# Local development (Windows + WSL2)

This is an evaluation setup only. It has not yet been executed by the project team. Use synthetic data, keep the development server local, and do not deploy to the internet.

## Prerequisites

Docker Desktop with WSL2 integration, an Ubuntu WSL distribution, Git, VS Code with Dev Containers and WSL extensions. Allocate sufficient resources (8 GB RAM recommended where available).

## 1. Prepare the upstream development container

In Ubuntu WSL, from this repository:

```bash
mkdir -p .local
cd .local
git clone https://github.com/frappe/frappe_docker.git
cd frappe_docker
cp -R devcontainer-example .devcontainer
cp -R development/vscode-example development/.vscode
code .
```

In VS Code run **Dev Containers: Reopen in Container**. Use the MariaDB configuration and review the sample credentials. Follow the current upstream guide if its directory structure has changed: https://github.com/frappe/frappe_docker/blob/main/docs/05-development/01-development.md

## 2. Initialize Frappe inside the development container

From `/workspace/development`, as the frappe user, on a fresh bench:

```bash
bench init --skip-redis-config-generation --frappe-branch version-16 frappe-bench
cd frappe-bench
bench set-config -g db_host mariadb
bench set-config -g redis_cache redis://redis-cache:6379
bench set-config -g redis_queue redis://redis-queue:6379
bench set-config -g redis_socketio redis://redis-queue:6379
```

Inspect Procfile and remove only Redis process entries if Redis is supplied by the separate containers. Follow the upstream instructions for service configuration and port forwarding. Create a fresh site (enter the local MariaDB root password and choose a unique administrator password when prompted):

```bash
bench new-site --mariadb-user-host-login-scope='%' development.localhost
bench get-app --branch version-16 erpnext https://github.com/frappe/erpnext.git
bench --site development.localhost install-app erpnext
bench get-app --branch version-16 https://github.com/BuildSuite-io/buildsuite_core.git
bench --site development.localhost install-app buildsuite_core
bench --site development.localhost migrate
bench --site development.localhost set-config developer_mode 1
bench build
bench --site development.localhost list-apps
bench start
```

Forward port 8000 locally in VS Code and open http://development.localhost:8000. Sign in as Administrator using the password chosen during site creation. If the hostname or port differs, use the upstream development instructions. Do not expose the database or development server publicly.

## 3. Verify and record

Expect `frappe`, `erpnext`, `buildsuite_core` in the installed apps. Record `bench version` and each app's git commit (`git -C apps/<app> rev-parse HEAD`), then test the workflow in evaluation.md. Branch names are compatibility targets, not reproducible pins. Pin the tested revisions before shared deployment.

BuildSuite install guide: https://www.buildsuite.io/open-source.html
