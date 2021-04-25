# Lancer Terraform sur un Devstack (Openstack)

## Pré-requis
* Windows 10 Pro
* accès internet
* 16 Go de RAM
* 50 Go de disque
* un CPU avec 4 cores

## Installer Devstack
### Installer multipass
https://multipass.run/  

puis lancer, dans une fenêtre PowerShell, la commande suivante pour vérifier que Ubuntu 18.04 est toujours disponible  
```console
multipass find
```

### créer une VM Ubuntu 18.04
Créer un fichier cloud-config.yaml avec le contenu suivant :  
```yaml
#cloud-config

users:
  - default
  - name: pfi93000
    gecos: moi
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users
    shell: /bin/bash
    ssh_authorized_keys:
      - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAII08iQo7RXwnwpmOrywa+zbkKKKfn5JWmTiYtTQ1pQvS ed25519-key-20210116
  - name: stack
    gecos: devstack
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users
    shell: /bin/bash
    homedir: /opt/stack

network:
  version: 1
  config:
    - name: eth0
      dhcp4: true

package_update: true
package_upgrade: true

packages:
 - git
 - gparted
 - net-tools
# - python-wheel

runcmd:
 - mkdir -p /opt/stack/.cache/pip 
 - chmod 777 -R /opt/stack/.cache
 - echo 'export XDG_SESSION_TYPE=wayland' >> /opt/stack/.profile

power_state:
  delay: "+1"
  mode: reboot
  message: Reboot en cours
  timeout: 30
  condition: True
final_message: "Fin de l'installation. Reboot dans une minute, merci d'attendre encore un peu."
```

Puis lancer la commande suivante :  
```console
multipass launch --name devstack -c 3 -d 40G -m 5G --cloud-init cloud-config.yaml 18.04
```
et vérifier la création de la VM avec la commande suivante :  
```console
cat C:\Windows\System32\drivers\etc\hosts.ics
```

Remarque : pour effacer une VM, il faut lancer les commandes suivantes :  
```console
multipass delete devstack
multipass purge
```

### PuTTY
https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

Hostname :  devstack.mshome.net  
Port : 22  
Connection/Data - Auto-login username : pfi93000  
Connection/SSH/Auth - Private key file for authentication: https://github.com/pfi93000/devstack_terraform/blob/main/cl%C3%A9%20priv%C3%A9e.ppk  
Session - Saved Sessions - Devstack     puis   Save    puis Open  
Accepter l'empreinte  

Remarque : Vous pouvez créer votre propre couple de clés SSH privée/publique, avec PUTTYGEN. Il faudra adapter la ligne 'ssh_authorized_keys' du fichier cloud-config.yaml avec la clé publique et refaire la VM. La clé privée sera à mettre dans PuTTY.  

### Installer devstack
```console
sudo su - stack
cd $HOME

git clone https://opendev.org/openstack/devstack
cd devstack
echo '
[[local|localrc]]
ADMIN_PASSWORD=secret
DATABASE_PASSWORD=$ADMIN_PASSWORD
RABBIT_PASSWORD=$ADMIN_PASSWORD
SERVICE_PASSWORD=$ADMIN_PASSWORD' > local.conf

# correction non officielle
sed -i '/cmd_pip..upgrade/s/\\/--ignore-installed wheel \\/' inc/python

./stack.sh
# et attendre 1h30
```

Remarque : Devstack n'aime pas les changements d'IP de notre VM, et cela va arriver. Il faudra alors lancer la commande suivante, avant de refaire aussi l'étape Téléchargement du fichier openrc.sh :  
```console
sudo su - stack
cd devstack
if ! grep pip.20.3 /opt/stack/tempest/requirements.txt ; then echo 'pip<20.3' >> /opt/stack/tempest/requirements.txt ; fi
export OFFLINE=True
./unstack.sh && ./stack.sh
```

### Téléchargement du fichier openrc.sh
http://devstack.mshome.net/dashboard  
admin  /  secret  
en haut à gauche, choisir le projet admin
cliquer en haut à droite sur l'utilisateur admin, puis télécharger le "fichier OpenStack RC"  
Mettez ce fichier dans votre VM devstack, dans le home de l'utilisateur pfi3000, sous le nom /home/pfi93000/admin-openrc.sh
Mettez en dur votre mot de passe (secret) dans ce fichier à la place de la question  

## Installer terraform
### Installation de terraform et du plug-in openstack à la main
```console
sudo su - pfi93000
mkdir -p $HOME/.local/bin
source $HOME/.profile
cd $HOME/.local/bin
wget https://releases.hashicorp.com/terraform/0.14.4/terraform_0.14.4_linux_amd64.zip
unzip terraform_*.zip
terraform -version

mkdir $HOME/code
cd $HOME/code
mkdir -p terraform.d/plugins/registry.terraform.io/terraform-provider-openstack
cd terraform.d/plugins/registry.terraform.io/terraform-provider-openstack
wget https://releases.hashicorp.com/terraform-provider-openstack/1.35.0/terraform-provider-openstack_1.35.0_linux_amd64.zip
cd $HOME/code
```

### terraform init
```console
cd $HOME/code
echo 'terraform {
  # OpenStack uniquement
  #backend "swift" {
  #  container         = "terraform-state"
  #  archive_container = "terraform-state-archive"
  #}
  required_providers {
    openstack = {
      source = "terraform-provider-openstack/openstack"
      version = "1.35.0"
    }
  }
}
' > terraform.tf
terraform init
```

### terraform plan
```console
echo 'provider "openstack" {
  # Configuration options
} ' > providers.tf

echo 'variable "reseau_externe" {
  default = "public"
  type    = string
}' > variables.tf

echo '#https://registry.terraform.io/providers/terraform-provider-openstack/openstack/latest/docs

data "openstack_networking_network_v2" "network" {
  name = var.reseau_externe
}' > main.tf

echo 'output "id" {
  value = data.openstack_networking_network_v2.network.id
}' > outputs.tf

source /home/pfi93000/admin-openrc.sh
terraform plan -out plan.txt
```

### terraform apply
```console
terraform apply "plan.txt"
```

