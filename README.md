# WireGuard Remote Service Access – Ansible

An Ansible-automated WireGuard VPN solution for the remote maintenance of video surveillance systems and network video recorders (NVRs).

The goal of this project is to provide secure remote maintenance access to a customer site without requiring a public IP address or inbound port forwarding at the customer site. A Debian VPS with a public IP address acts as the central hub for WireGuard connections.

This project was developed as the final project for a server administration course.

## Architecture

```text
Fedora Client                 Debian VPS                 Keenetic Hero 5G
10.77.0.2/32                 10.77.0.1/24                10.77.0.3/24
     |                            |                            |
     +------- WireGuard ----------+--------- WireGuard --------+
                                                               |
                                                         Customer LAN
                                                        192.168.1.0/24
                                                               |
                                                             NVR
                                                        192.168.1.100
                                                         HTTPS / 443
```

| Device | Role | Operating system |
| --- | --- | --- |
| VPS | VPN hub and traffic routing | Debian |
| Client | Ansible control node and remote maintenance workstation | Fedora |
| Keenetic | VPN router at the customer site | KeeneticOS |
| NVR | Network video recorder to be maintained remotely | Device-specific |

Fedora and Keenetic establish VPN connections to the VPS. Maintenance traffic to the NVR is routed through the VPN tunnel, while other traffic from Fedora uses its regular internet connection (split tunneling).

## Prerequisites

- A Fedora workstation with a user account that has sudo privileges.
- A Debian VPS with a public IP address, working SSH access, and a user account with sudo privileges. This project uses passwordless sudo on the VPS.
- A Keenetic Hero 5G (KN-4110) or compatible router. The implementation was developed using KeeneticOS 5.01.C.10.0-0.
- A working internet connection and SSH access on the Keenetic router. The WireGuard VPN component must be installed beforehand.
- Fedora must be able to reach the Keenetic management IP address over the local network during deployment.
- The NVR's network settings and HTTPS management interface must be configured beforehand.
- If the VPS provider uses an external firewall, it must allow SSH access and UDP port 51820.
- UFW must be installed and enabled on the VPS. Make sure that SSH access is allowed before enabling the firewall.

The WireGuard packages are automatically installed on Debian and Fedora by the playbook. Installation of Keenetic software components is outside the scope of the automation.

## 1. Install the Ansible Environment

Install Git, Ansible, and `sshpass` on Fedora. The latter is used when required for SSH password authentication:

```bash
sudo dnf install git ansible sshpass
```

Install the Ansible collection containing the UFW module:

```bash
ansible-galaxy collection install community.general
```

Verify the installation:

```bash
ansible --version
ansible-galaxy collection list community.general
```

## 2. Clone the Repository

```bash
git clone https://github.com/m1seno/wg-ansible.git
cd wg-ansible
```

If the repository is private, authenticate with GitHub or use the SSH URL:

```bash
git clone git@github.com:m1seno/wg-ansible.git
```

## 3. Prepare the Devices

### Debian VPS

Make sure that SSH authentication works and that the Ansible user has the required sudo privileges. Python 3 is required for Ansible modules, and UFW is required for firewall management.

If necessary, install the missing packages on the VPS:

```bash
sudo apt update
sudo apt install python3 ufw
```

If you are enabling UFW for the first time, allow the SSH port before enabling the firewall. This example assumes port 22:

```bash
sudo ufw allow 22/tcp
sudo ufw enable
```

Test SSH access from Fedora (replace the example IP address with the actual public IP address of the VPS):

```bash
ssh ansimi@203.0.113.10
```

### Keenetic

1. Set the administrator password and configure a working internet connection.
2. Install the SSH and WireGuard VPN components through the router's web interface.
3. Enable SSH management from the local network.
4. Connect Fedora and the NVR to the router's local network for deployment.

Test SSH access from Fedora:

```bash
ssh admin@192.168.1.1 'show interface Home'
```

### NVR

The following network settings are used in this implementation:

| Setting | Value |
| --- | --- |
| IP address | `192.168.1.100` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.1.1` |
| HTTPS port | `443` |

Make sure that the NVR is connected to the Keenetic local network and that its HTTPS management interface is accessible locally.

## 4. Configure the Inventory

Edit the `hosts.ini` file in the project directory. The following is an example:

```ini
[VPS]
VPS ansible_host=203.0.113.10 ansible_user=ansimi

[Client]
Client ansible_connection=local

[Keenetic]
Keenetic ansible_host=192.168.1.1 ansible_user=admin
```

Keep your existing inventory grouping if it differs from this example and already works. The host names `VPS`, `Client`, and `Keenetic` must match the playbook targets and the `hostvars` references.

Verify the inventory structure:

```bash
ansible-inventory --graph
```

Python is not required on Keenetic because the router is configured using Ansible's `raw` module. The Keenetic play uses `gather_facts: false` and `become: false`.

## 5. Configure the Variables

The shared configuration variables are stored in `group_vars/all.yml`.

Review at least the following settings before running the playbook:

```yaml
# WireGuard network
wireguard_vps_ip: 10.77.0.1
wireguard_client_ip: 10.77.0.2
wireguard_keenetic_ip: 10.77.0.3

# WireGuard server
wireguard_endpoint_ip: 203.0.113.10
wireguard_port: 51820

# Keenetic interface
keenetic_wg_interface: Wireguard0
keenetic_wg_description: Remote_service_access
keenetic_wg_netmask: 255.255.255.0

# Keepalive
keenetic_wg_keepalive: 25
wireguard_client_keepalive: 25

# Maintenance target
maintenance_ip: "{{ wireguard_client_ip }}"
nvr_ip: 192.168.1.100
nvr_port: 443
```

> `203.0.113.10` is an example IP address reserved for documentation. Replace it with the actual public IP address of your VPS in both the inventory and the variable file. The example above is only an excerpt of the variable file: retain the other variables, command definitions, and regular expressions required by the project.

WireGuard keys are generated automatically. References to the public keys are defined in the same variable file:

```yaml
wireguard_vps_public_key: "{{ hostvars['VPS'].wireguard_public_key }}"
wireguard_client_public_key: "{{ hostvars['Client'].wireguard_public_key }}"
wireguard_keenetic_public_key: "{{ hostvars['Keenetic'].wireguard_public_key }}"
```

The keys are loaded into host-specific Ansible facts during playbook execution. There is no need to enter the keys manually.

## 6. Run the Playbook

Before the first run, make sure that neither Debian nor Fedora has an existing, manually started `wg0` interface that would prevent the systemd service from starting. Do not stop an active VPN connection if it is your only management path.

Check the playbook syntax:

```bash
ansible-playbook site.yml --syntax-check
```

Run the complete playbook on Fedora:

```bash
ansible-playbook site.yml -k -K
```

- `-k` (`--ask-pass`): prompts for the Keenetic SSH password.
- `-K` (`--ask-become-pass`): prompts for the Fedora sudo password.

The VPS uses SSH key authentication and passwordless sudo, as configured in this project. If `ask_pass` and `become_ask_pass` are already enabled in `ansible.cfg`, the following command is sufficient:

```bash
ansible-playbook site.yml
```

The playbook runs in the following order:

1. **Debian:** install WireGuard packages, configure IP forwarding and UFW rules, and generate keys.
2. **Fedora:** install WireGuard packages and generate keys.
3. **Keenetic:** configure the WireGuard interface, retrieve its public key, configure the firewall and peer, and activate the interface.
4. **Debian:** create `wg0.conf` and start the WireGuard service.
5. **Fedora:** create `wg0.conf` and start the WireGuard service.

Run the complete playbook because the device configurations depend on Ansible facts generated during the same execution. Running with `--limit Keenetic` alone is not sufficient to configure the peer without the VPS public key.

## 7. Verify the VPN Connection

Check the WireGuard status on Fedora and the VPS:

```bash
sudo wg show
sudo systemctl is-active wg-quick@wg0
```

The VPS should display two peers (Fedora and Keenetic) with successful handshakes. Fedora should display one peer (the VPS).

From Fedora, verify connectivity to the VPS VPN address and the route to the NVR:

```bash
ping -c 4 10.77.0.1
ip route get 192.168.1.100
```

The route to the NVR should use the `wg0` interface. Also check the status of the Keenetic tunnel from the local network:

```bash
ssh admin@192.168.1.1 'show interface Wireguard0'
```

A working tunnel is expected to report `link: up`, `connected: yes`, and `online: yes`.

Test the NVR HTTPS management connection:

```bash
curl -vk --connect-timeout 5 https://192.168.1.100
```

The `-k` option disables TLS certificate verification for this troubleshooting test only. Use a trusted certificate for normal operation.

If the connection works, open the NVR management interface in a web browser at `https://192.168.1.100`. Due to the firewall rules, the NVR or the Keenetic VPN address may not respond to ping even when HTTPS access works correctly.

## 8. Test Idempotency

Run the same playbook again without changing any settings:

```bash
ansible-playbook site.yml -k -K
```

Expected result:

```text
PLAY RECAP
Client   : changed=0  unreachable=0  failed=0
Keenetic : changed=0  unreachable=0  failed=0
VPS      : changed=0  unreachable=0  failed=0
```

In the Linux roles, Ansible modules automatically detect file and service changes. On Keenetic, the running configuration is read before and after configuration commands are executed. Volatile metadata lines (`Agent` and `Last change`) are excluded from the comparison. A handler saves the router configuration when a change is detected.

`changed=0` means that the managed configuration did not change. Keenetic CLI commands may still be executed again, so the operational state of the tunnel must be verified separately. Check mode (`--check`) does not simulate Keenetic configuration or all stages that depend on generated keys.

## Project Structure

```text
wg-ansible/
├── ansible.cfg
├── hosts.ini
├── site.yml
├── group_vars/
│   └── all.yml
├── roles/
│   ├── firewall/
│   ├── wireguard_server/
│   ├── wireguard_client/
│   ├── wireguard_keys/
│   └── wireguard_keenetic/
│       ├── handlers/
│       │   └── main.yml
│       └── tasks/
│           ├── main.yml
│           ├── interface.yml
│           ├── keys.yml
│           ├── config.yml
│           ├── firewall.yml
│           ├── peer.yml
│           └── activate.yml
├── README.md
└── LICENSE
```

The Linux roles follow the package–file–service configuration management pattern. The Keenetic role uses CLI commands and configuration comparison to detect changes.

## Security and Limitations

- WireGuard private keys and passwords must not be committed to the Git repository.
- Linux key and configuration files are protected with `0600` file permissions. Tasks handling secrets use `no_log: true`.
- UFW on the VPS allows forwarded traffic from the maintenance workstation to the NVR IP address. The Keenetic ACL restricts remote maintenance access to TCP port 443 on the NVR.
- The current implementation is designed for one maintenance workstation and one customer site. Removal of existing, unnecessary peers or firewall rules has not been automated.
- Successful playbook execution alone does not prove that the VPN connection or firewall works as intended. End-to-end connectivity and access restrictions must be tested before production use.

## License

See the [LICENSE](LICENSE) file for the licensing terms of this project.
