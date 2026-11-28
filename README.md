reNgine: A Practical Guide to Automated Web Application Reconnaissance

Student project report (IEEE journal format) on reNgine, an open-source framework that automates the reconnaissance phase of web application security assessment. The report explains what reNgine is, why it is used, where and when it is appropriate, and how to install it and register a target, using an authorized online store as the case study.

Author: Essam Saed Essam Muwahed
Supervisor: Assoc. Prof. Dr. Jehad M. Hamamreh
Program: Cyber Security, An-Najah National University, Nablus, Palestine
Year: 2026

Educational use only. Use reNgine only on systems you own or have explicit written permission to test.

Environment
Item	Value
Host	Windows 11, Intel Core i7-12700H, 16 GB RAM
Hypervisor	Oracle VirtualBox 7.2.22
Guest	Ubuntu 26.04.1 LTS, 4 vCPUs, 8 GB RAM, 100 GB VDI (dynamic)
Containers	Docker Engine 29.10.1, Docker Compose v5.8.1
reNgine	v2.2.0 (commit de4199222cca5618f1255930ce78987e47d43a99)
Access	Chrome on the host via https://127.0.0.1:8443
Repository structure
.
├── rengine_report.tex     # LaTeX source of the report (IEEEtran, journal)
├── fig_*.png              # Screenshots and figures used in the report
└── README.md
1. Prepare the Ubuntu virtual machine

Check the system and install the basic tools:

bash
lsb_release -a
free -h
nproc

sudo apt update && sudo apt upgrade -y
sudo apt install -y git make curl nano
2. SSH access and NAT port forwarding

Install the SSH server in the guest (this also makes copy and paste easy from the host):

bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh

In VirtualBox, open Settings → Network → Adapter 1 → Advanced → Port Forwarding and add two TCP rules:

Name	Host IP	Host port	Guest IP	Guest port
ssh	127.0.0.1	2222	10.0.2.15	22
rengine	127.0.0.1	8443	10.0.2.15	443

Then connect from Windows PowerShell:

powershell
ssh rengine@127.0.0.1 -p 2222
3. Install Docker and reNgine
bash
# Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Verify Docker
docker --version
docker compose version
sudo docker run hello-world

# reNgine
git clone https://github.com/yogeshojha/rengine.git
cd rengine

# Record the exact version
git rev-parse HEAD

Edit the configuration file:

bash
nano .env

Values to change in .env (use strong unique passwords and never commit this file):

ini
AUTHORITY_PASSWORD=<strong-unique-password>
POSTGRES_PASSWORD=<strong-unique-password>
DOMAIN_NAME=127.0.0.1

Generate the certificates, build, start, and create the administrator account:

bash
sudo make certs
sudo make build      # about 41 minutes on the configured VM
sudo make up
sudo make username

Check that all seven services are running:

bash
sudo docker ps
4. Open the web interface

From Chrome on the Windows host:

https://127.0.0.1:8443

reNgine uses a self-signed certificate, so the browser shows a warning that must be accepted manually. Log in with the administrator account, then go to Targets → Add Targets and enter the authorized hostname without the protocol prefix (for example example.com, not https://example.com).

5. Troubleshooting

502 Bad Gateway after a start or restart. The worker container installs several tools first. Wait a few minutes (about 8 minutes in this setup) and reload the page.

HTTP 500 when starting a scan. Find the container that keeps restarting and read its logs:

bash
cd ~/rengine

# State of all containers (look for "Restarting" or a very recent "Up")
sudo docker ps -a

# Restart count, out-of-memory flag, and memory limit
sudo docker inspect -f '{{.Name}} restarts={{.RestartCount}} oom={{.State.OOMKilled}} mem_limit={{.HostConfig.Memory}}' $(sudo docker ps -aq)

# Recent logs of the web and worker containers
sudo docker compose logs --tail=100 web celery

# Resource usage and free space
sudo docker stats --no-stream
free -h
df -h /

In this project, the cause was a container that kept restarting (51 attempts), and it was fixed by giving it more space.

Building the PDF

The report uses the IEEEtran class and the packages cite, amsmath, graphicx, booktabs, xcolor, enumitem, tikz, url, and hyperref.

bash
pdflatex rengine_report.tex
pdflatex rengine_report.tex   # run twice to resolve references

The bibliography is written inline, so no BibTeX step is needed. The report can also be compiled on Overleaf by uploading the .tex file together with the fig_*.png images.

Scope, authorization, and ethics
The only target is a small online store whose owner gave written permission; the scope is limited to that single hostname.
Port scanning, subdomain enumeration, denial-of-service, and any exploitation or data access were excluded; intensive stages run at a low request rate.
Detailed scan results and screenshots of the target are not published in order to protect the owner's information.
References
reNgine: https://github.com/yogeshojha/rengine
reNgine documentation: https://rengine.wiki
OWASP Amass: https://github.com/owasp-amass/amass
Nuclei: https://github.com/projectdiscovery/nuclei
