## Rebuild WireGuard VM — Command Runbook

This assumes:

* Repo is cloned

* Proxmox credentials are available

* Router port forwarding + DDNS already exist

0️⃣ Prerequisites (one-time per machine)

    terraform --version
    ansible --version


Ensure:

* Terraform installed

* Ansible installed

* SSH key exists (~/.ssh/ansible)

1️⃣ Clone the repo and enter it

    git clone <your-repo-url>
    cd homelab

2️⃣ Export Proxmox credentials (session-based)

    export TF_VAR_proxmox_api_token="terraform@pve!terraform=REDACTED"
    export TF_VAR_proxmox_endpoint="https://proxmox:8006"

(Or however your variables are named.)

3️⃣ Terraform: initialize providers
    
    cd terraform
    terraform init

* Only needed:

* first run

* provider changes

* new machine

4️⃣ Terraform: create or recreate the VM
Normal create/update

    terraform apply

Forced rebuild (clean slate)

    terraform destroy
    terraform apply


Terraform will:

* clone the Debian template

* configure cloud-init

* create the WireGuard VM

* wait for it to boot

5️⃣ Verify VM is reachable (sanity check)

From your workstation:

    ssh -i ~/.ssh/ansible ansible@<vm-ip>


If this fails, stop here — Ansible won’t work yet.

6️⃣ Ansible: configure WireGuard

    cd ../automation   # or whatever you renamed ansible/
    ansible-playbook -i inventory.ini site.yml

Ansible will:

* install WireGuard

* generate server + peer keys

* render wg0.conf

* enable routing + NAT

* generate client configs + QR codes locally

7️⃣ Import client configs

On your workstation:

    ls artifacts/wireguard/

Import:

* desktop.conf → desktop WireGuard

* phone.png → scan with phone app

8️⃣ Verify VPN works

On the WireGuard VM:

    sudo wg show


On client:

* handshake timestamp updates

* RX/TX increments

Test:

    https://<proxmox-ip>:8006

Minimal “I forgot everything” summary

If you remember nothing else, remember this:

    terraform init
    terraform apply
    ansible-playbook -i inventory.ini site.yml


That’s the whole system.

Optional hardening steps (post-rebuild)

* Confirm only UDP 51820 is forwarded

* Confirm Proxmox + SSH not exposed publicly

* Rotate WireGuard keys if this is a new VM

* Re-import client configs

