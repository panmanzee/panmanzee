# Hello, I'm Pan! 👋

Welcome to my GitHub. I'm a third-year Computer Engineering student at KMITL in Bangkok, Thailand.

I enjoy networking, cloud and security, and I love learning how things work from the ground up. I'm aiming for a career as a DevOps engineer, and I'm always looking for ways to grow. My small Proxmox homelab, built on spare hardware, is where I practise, experiment and learn something new every week.

## About me

- 🎓 Year 3, Computer Engineering at KMITL
- 🌐 Interested in networking, cloud and security
- 🌱 Always learning and improving
- 🗣️ Thai and English
- 🔎 Looking for an Internship and Co-op as a DevOps, cloud or network engineer

## Skills

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Containerlab](https://img.shields.io/badge/Containerlab-1D63ED?style=for-the-badge)
![FRRouting](https://img.shields.io/badge/FRRouting-1793D1?style=for-the-badge)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

## Projects

### [pandeploy](https://github.com/panmanzee/pandeploy)
**In plain words:** a mini cloud platform I built and run at home, where people can sign up and put their app online in about a minute.

**Technical:** a Heroku-style platform-as-a-service on one home server. A FastAPI portal drives Coolify and Traefik to run customer containers with per-plan CPU and RAM limits, and clones VMs on Proxmox with cloud-init. All public traffic enters through a Cloudflare Tunnel, so no router ports are open.

### [pan-company-network](https://github.com/panmanzee/pan-company-network)
**In plain words:** a full company network (head office, a branch and an internet provider) that I build with code instead of manual setup, and it switches to a backup internet line in under a second if one fails.

**Technical:** one YAML file renders the router configs with Jinja2, Containerlab runs them, and Ansible applies and verifies them idempotently. It has dual-ISP eBGP with BFD failover in 0.7 s, WireGuard and OSPF between sites, nftables firewalls, Prometheus and Grafana monitoring, and pytest checks in CI.

### [aws-delivery-platform](https://github.com/panmanzee/aws-delivery-platform)
**In plain words:** an automatic pipeline that tests, secures and releases a web service, and lets me roll it back safely when something goes wrong.

**Technical:** GitOps delivery for a FastAPI service. GitHub Actions runs tests, Trivy scans and Terraform validation, then pushes the image to GHCR, and Argo CD syncs it to Kubernetes (kind). Terraform builds the AWS network on LocalStack, and Prometheus SLO burn-rate alerts drive a rollback drill.

## Contact

I'm always happy to connect and chat. Feel free to reach out on any of these:

- 💼 LinkedIn: [Pongpanot Sribenjaluk](https://www.linkedin.com/in/pongpanot-sribenjaluk-802346413)
- 💬 Discord: [panmanzee](https://discord.com/users/546353067319361536)
- 📸 Instagram: [@pmz_napwok](https://www.instagram.com/pmz_napwok/)
- 👥 Facebook: [mrpan.pan.319](https://www.facebook.com/mrpan.pan.319)
- 🟢 LINE: [kowpanj2](https://line.me/ti/p/cUDLRaXshS)
