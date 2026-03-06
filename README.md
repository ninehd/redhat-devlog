# 🎩 RedHat DevLog

> Documenting my deep-dive into the Red Hat ecosystem.

---

## 🎯 Technical Objectives

| Area | Goal |
|---|---|
| **System** | Fedora/RHEL proficiency, SELinux security policies, Ansible automation |
| **Cloud-Native** | Quarkus expertise (JVM vs Native), Kubernetes/OpenShift deployments |
| **Infrastructure** | Podman (daemonless containers), bare-metal server management |
| **Open Source** | Active contributions to Red Hat products |

---

## 🏗️ Lab Stack

```
Hardware   : Dedicated physical PC — Fedora (bare-metal)
IDE        : VS Code Remote SSH (Mac → Fedora)
Containers : Podman (rootless, daemonless)
Automation : Ansible
Java       : Quarkus + GraalVM/Mandrel (native compilation)
Platform   : Red Hat Developer Sandbox (OpenShift)
```

---

## 📁 Repository Structure

```
redhat-devlog/
│
├── logs/                        # Technical journal — one file per topic
│   └── NN-<topic>.md            # e.g. 01-fedora-setup.md
│
├── playbooks/                   # Ansible playbooks for lab configuration
│   ├── fedora-post-install.yml  # Base system setup
│   ├── dev-tools.yml            # Dev environment provisioning
│   └── security-hardening.yml  # SELinux + firewall config
│
└── contributions/               # Open source contribution tracking
    └── CONTRIBUTIONS.md         # Log of PRs, issues, reviews
```

---

## 🗂️ Portfolio

The projects built during this journey live in their own dedicated repositories:

| Repo | Description |
|---|---|
| [quarkus-donation-app](https://github.com/ninehd/quarkus-donation-app) | Production-ready Quarkus microservice — resilience, observability, native image |
| [k8s-manifests](https://github.com/ninehd/k8s-manifests) | Kubernetes / OpenShift deployment configs |

---

## 📓 Logbook

Entries follow the format `logs/NN-<topic>.md` — numbered by topic, not by date.

Each entry covers one or more topics explored during a session, with commands, config snippets, and an **Open Questions** section for threads to pull on later.

---

## 🛠️ Reproduce the Lab

```bash
# Clone the repo
git clone https://github.com/ninehd/redhat-devlog.git
cd redhat-devlog

# Run the base Fedora post-install playbook
ansible-playbook playbooks/fedora-post-install.yml -K
```

> Prerequisites: Ansible installed on your control machine
