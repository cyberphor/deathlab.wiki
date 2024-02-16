## Welcome to the deathlab wiki!

## Installation
**Step 1.** Download the software required. 

**Step 2.** Download Death Lab. 
```bash
git clone https://github.com/cyberphor/deathlab
```

**Step 3.** Login to Azure.
```bash
az login
```

**Step 4.** Set your subscription. 
```bash
az account set --subscription "Personal"
```

**Step 5.** Run Terraform. 
```bash
terraform -chdir=terraform init
terraform -chdir=terraform plan
terraform -chdir=terraform apply
```

**Step 6.** Run Terraform again when you want to tear down Death Lab.
```bash
terraform -chdir=terraform destroy
```

## Usage
### Account Information
| Role         | Username          | Password         |
| ------------ | ----------------- | ---------------- |
| Domain Admin | buzz.lightyear.da | 1qaz2wsx!QAZ@WSX | 
| User         | buzz.lightyear    | 1qaz2wsx!QAZ@WSX |

### Network Information
| Virtual Machine   | Hostname | IP Address     | Operating System    | Apps             |
| ----------------- | -------- | -------------- | ------------------- | ---------------- |
| Firewall          | FW01     | 192.168.56.254 | FreeBSD             | pfsense          |
| Workstation       | WK01     | 192.168.56.01  | Windows 11          | Chrome           |
| Domain Controller | DC01     | 192.168.56.129 | Windows Server 2019 | Active Directory |
| Email Server      | MX01     | 192.168.56.130 | Windows Server 2019 | Mail Server      |
| Event Collector   | EC01     | 192.168.56.193 | Windows Server 2019 | Winlogbeat       |
| SIEM Server       | SIEM     | 192.168.56.194 | CentOS 7            | Elastic          |
| Adversary         | APT0     | DHCP Lease     | Kali Linux          | Hacker Tools     |


### Hardware Requirements
* CPU: 16 cores
* RAM: 32 GBs
* Disk Space: 500 GBs 

### Software  Requirements
**Programs**  
[VirtualBox (7.0.6)](https://www.virtualbox.org/wiki/Downloads)
* Error 1: Multiple CPUs. 
  * `["modifyvm", "{{.Name}}", "--ioapic", "on"]`
  * `["modifyvm", "{{.Name}}", "--nic1", "bridged"]`
* Error 2: "ERROR [COM]: aRC=VBOX_E_NOT_SUPPORTED (0x80bb0009) aIID={00892186-a4af-4627-b21f-fc561ce4473c} aComponent={GuestWrap}".
  * Removed `disk_size: 60000`

[Packer (1.8.6)](https://developer.hashicorp.com/packer/downloads)
```pwsh
$env:PACKER_LOG=1
$env:PACKER_LOG_PATH="packer.log"
```
  
[Vagrant (2.3.4)](https://developer.hashicorp.com/vagrant/downloads)

**WinRM Parameters**  
You must use "Plaintext" for your WinRM communication transport because the default "Negotiate" will stop working after the Domain Controller is installed.   
* [https://groups.google.com/forum/#!topic/vagrant-up/sZantuCM0q4](https://groups.google.com/forum/#!topic/vagrant-up/sZantuCM0q4)  
* [https://github.com/StefanScherer/adfs2/blob/master/Vagrantfile](https://github.com/StefanScherer/adfs2/blob/master/Vagrantfile)