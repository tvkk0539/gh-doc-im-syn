# 🔄 Docker/GHCR Image Sync Workflow

This repository contains a **GitHub Actions workflow** that copies container images from one registry to another.  
It supports both **Docker Hub** and **GitHub Container Registry (GHCR)**, whether public or private.

---

## 🚀 Features
- Pulls an image from **Docker Hub** or **GHCR**
- Re‑tags it and pushes to **your own account**
- Works with **public and private images**
- Secure: all credentials are stored in **GitHub Secrets**
- Flexible: configure source and destination without editing the workflow

---

## 📂 Repository Structure


---

## ⚙️ Setup Instructions

1. **Add the workflow**  
   Save the provided workflow as:  
   `.github/workflows/image-sync.yml`

2. **Configure Secrets**  
   Go to your repo → **Settings → Secrets and variables → Actions** and add:

| Secret Name              | Example Value                          | Required For |
|---------------------------|----------------------------------------|--------------|
| `SOURCE_IMAGE`           | `nginx:latest` or `ghcr.io/org/app:1.0` | Always       |
| `DEST_IMAGE`             | `ghcr.io/youruser/nginx:latest`        | Always       |
| `SOURCE_DOCKER_USERNAME` | `sourceuser`                           | Private Docker Hub source |
| `SOURCE_DOCKER_PASSWORD` | `******`                               | Private Docker Hub source |
| `SOURCE_GHCR_USERNAME`   | `source-gh-user`                       | Private GHCR source |
| `SOURCE_GHCR_PAT`        | `ghp_xxx` (PAT with `read:packages`)   | Private GHCR source |
| `DEST_DOCKER_USERNAME`   | `your-dockerhub-user`                  | Docker Hub destination |
| `DEST_DOCKER_PASSWORD`   | `******`                               | Docker Hub destination |
| `DEST_GHCR_USERNAME`     | `your-gh-user`                         | GHCR destination |
| `DEST_GHCR_PAT`          | `ghp_xxx` (PAT with `write:packages`)  | GHCR destination |

3. **Trigger the workflow**  
   - Run manually from the **Actions tab** (`workflow_dispatch`)  
   - Or let it run on schedule (default: daily at 03:00 UTC)

---

## 🛠️ Example

Copy the public `nginx:latest` image from Docker Hub into your GHCR account:

- `SOURCE_IMAGE = nginx:latest`  
- `DEST_IMAGE = ghcr.io/youruser/nginx:latest`  
- Add `DEST_GHCR_USERNAME` and `DEST_GHCR_PAT` secrets  

Run the workflow → it will pull from Docker Hub and push into your GHCR namespace.

---

## 📜 License
This project is licensed under the **MIT License**.  
You’re free to use, modify, and share it — attribution appreciated.

---

## 🙌 Contributing
Feel free to open issues or PRs if you’d like to extend this workflow (e.g. syncing multiple images, adding matrix builds, or supporting other registries).
