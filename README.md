# Ansible Lab: Configure Web Servers on AWS EC2

Hands-on Ansible lab: one **control node** configures two **Ubuntu web servers** on AWS EC2 over SSH. The playbooks install packages, create users and directories, deploy a web page with each server's hostname, and keep Nginx running. Running them twice proves **idempotency**, and a manual "drift" test shows Ansible repairing only what is broken.

## Architecture

```
                  SSH (port 22)
┌──────────────┐ ───────────────► ┌──────────────┐
│ Control node │                  │   server1    │  Nginx :80
│  (Ansible)   │ ───────────────► ├──────────────┤
└──────────────┘                  │   server2    │  Nginx :80
                                  └──────────────┘
```

- **Control node:** the only machine with Ansible installed.
- **Managed nodes:** need only SSH and Python (Ubuntu has both). No agent.

## Project structure

```
.
├── ansible.cfg          # Project settings (inventory path, defaults)
├── inventory.ini        # Managed servers and connection variables
├── group_vars/          # Variables shared by a group of hosts
├── templates/           # Jinja2 templates (e.g. the web page)
├── 01-basics.yml        # First playbook: connectivity and basic tasks
├── 02-webserver.yml     # Install and run Nginx, deploy the page
├── 03-users.yml         # Users and directories
├── 04-tags.yml          # Run only parts of a playbook with tags
└── CHEATSHEET.md        # Common commands
```

## Prerequisites

- 3 EC2 instances (Ubuntu): 1 control node, 2 managed nodes
- The same SSH key pair on both managed nodes
- Security group of the managed nodes: **port 22** from the control node, **port 80** for the web demo

## 1. Install Ansible on the control node

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible   # Ansible's official PPA (newer than Ubuntu's)
sudo apt install -y ansible
ansible --version
```

## 2. Give the control node the SSH key

The managed nodes have the **public** key. The control node needs the matching **private** key to log in to them.

On the control node:

```bash
mkdir -p ~/keys
```

From your own computer:

```bash
scp -i "<your-key>.pem" "<your-key>.pem" ubuntu@<control-node-public-dns>:/home/ubuntu/keys/
```

Back on the control node:

```bash
chmod 400 ~/keys/<your-key>.pem
```

> In production, avoid copying private keys to servers. Generate a dedicated key on the control node (`ssh-keygen`) and add only its public key to the managed nodes, or use SSH agent forwarding.

## 3. Trust the managed nodes' host keys

Ansible can't answer SSH's first-time `yes/no` prompt, so the first connection fails with `Host key verification failed`. Add the servers' fingerprints once:

```bash
ssh-keyscan -H <server1-ip> <server2-ip> >> ~/.ssh/known_hosts
```

## 4. Configure the inventory

Put the managed nodes' IPs in `inventory.ini`, then check:

```bash
ansible-inventory --graph
ansible all -m ping
ansible web -m command -a "hostname"
```

Expected: `SUCCESS` and `"ping": "pong"` for each server.

## 5. Run the playbooks

```bash
ansible-playbook 01-basics.yml
ansible-playbook 02-webserver.yml --check --diff   # dry run: show what would change
ansible-playbook 02-webserver.yml                  # apply
ansible-playbook 02-webserver.yml                  # run again: changed=0 (idempotent)
```

Open `http://<server1-ip>` and `http://<server2-ip>`: each page shows its own hostname.

## 6. Drift test: can Ansible repair only what is broken?

Stop Nginx by hand on **server2 only**:

```bash
sudo systemctl stop nginx
```

Run the playbook again from the control node:

```bash
ansible-playbook 02-webserver.yml
```

Ansible reports `changed` only for server2's Nginx service and `ok` for everything else, and the page is back online.

## Challenge

Using Ansible, on both servers:

1. Install nginx
2. Install git
3. Create the user `webadmin`
4. Create the directory `/opt/webapp`
5. Deploy an `index.html`
6. Start nginx
7. Enable nginx on boot
8. Show each server's hostname on its web page
9. Run the playbook twice
10. The second run must show `changed=0`

## What I learned

- **Agentless:** Ansible needs only SSH and Python on the servers.
- **Host keys:** `Host key verification failed` isn't a network error; it's SSH protecting against unknown servers. `ssh-keyscan` fixes it without turning the check off.
- **Idempotency:** tasks describe the desired state (`state: present`, `state: started`), so a second run changes nothing. On Ubuntu, installing Nginx already starts it, so the "make sure Nginx is running" task reported `ok`, not `changed`.
- **Drift repair:** re-running a playbook fixes manual changes on exactly the hosts where they happened.

## Clean up

Terminate all three EC2 instances when you finish, so they don't keep billing.
