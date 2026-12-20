# Installing SPINE on Microsoft Windows

## Open a PowerShell

Open a PowerShell, because it's easier to run commands. 

## Install VS Codium for code IDE

```powershell
winget install vscodium
```

## Install git for cloning source code

```powershell
winget install git
```

## Turn Windows features on

- Press Windows key
- Turn Windows features on or off

Enable these features: 

- Hyper-V
- Virtual Machine Platform
- Windows Hypervisor Platform
- Windows Subsystem for Linux

Then restart the computer

## Install Windows Subsystem for Linux

```powershell
wsl --install
```

Run updates on WSL

```powershell
sudo apt update
```

## Install prerequisites for Ansible in WSL

```bash
sudo apt install -y openssh-client
```

## Install python pip in WSL

```bash
sudo apt install -y python3 python3-pip
sudo apt install -y pipx python3-argcomplete
pipx install --include-deps ansible
pipx ensurepath
sudo apt install -y ansible-core
```

## Create directory for Ansible collections for computate.org

```powershell
mkdir -p ~/.ansible/collections/ansible_collections/computate_org
```

## Clone the spine Ansible Collection

```powershell
git clone https://codeberg.org/computate-ansible/spine.git ~/.ansible/collections/ansible_collections/computate_org/spine/
```

## Change directories into the spine collection

```powershell
cd ~/.ansible/collections/ansible_collections/computate_org/spine/
```
