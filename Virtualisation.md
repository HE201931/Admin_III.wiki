# Labo 1 : Découverte

La première étape à devoir réaliser avant d'entamer quoique ce soit est d'installer un hyperviseur (ici EXSi)

## Installation de l'hyperviseur

1. Télécharger le fichier .iso sur [EXSi](https://customerconnect.vmware.com/fr/downloads/details?downloadGroup=ESXI70U3G&productId=974&rPId=94297)
2. Créer une machine virtuelle avec le fichier iso téléchargé
3. Démarer la machine virtuelle et suivre les étapes d'installations de VMWare EXSi

Note : Si l'installation s'est déroulée correctement, une page contenant l'url d'administration de la machine vous sera montrée au redémarrage de la machine

![FinishedInstalll](https://user-images.githubusercontent.com/71380301/218412327-247f69ee-0023-49c7-855e-f67874fea996.png)

## Installation des machines CentOS 

1. Rendez-vous sur l'url du panneau d'administration de l'hyperviseur
Note : la version 8 de VMWare EXSi est utilisée
![Dashboardf](https://user-images.githubusercontent.com/71380301/218413143-94da00d9-d861-4d9a-8460-aab62b86c647.png)

2.Connectez-vous avec l'utilisateur 'root' et le mot de passe que vous aviez dû insérer à l'installation. Vous devriez arriver normalement sur l'image qui suit.
![Connected](https://user-images.githubusercontent.com/71380301/218413800-054111a8-df82-4d32-8d94-cd25b79a3405.png)

3. Avant d'installer les machines, il est nécessaire de se rendre sur le switch virtuel afin de configurer les vlans
Note : par défaut, il existe déjà deux ports virtuels qui ne seront pas utilisés. A la place, ils vont être créer manuellement.

![MiseEnReseau](https://user-images.githubusercontent.com/71380301/218414994-0bd3be3e-17a9-417e-b238-ef0739d04a38.png)
![VLAN1](https://user-images.githubusercontent.com/71380301/218415553-7241ad0f-dad2-4df0-9dae-9425f381f5b9.png)
![VLANFull](https://user-images.githubusercontent.com/71380301/218415558-2cc45366-e995-4adc-8821-2caa892bf2a1.png)

4. (Optionel) Si vous n'avez pas d'iso CentOS, vous pouvez vous rendre à l'adresse suivante [CentOS 7](https://www.centos.org/download/): ou directement télécharger l'ISO : [Direct Download](http://mirror.plusserver.com/centos/7.9.2009/isos/x86_64/CentOS-7-x86_64-Everything-2207-02.iso).

5. Créer votre banque de données 

![1](https://user-images.githubusercontent.com/71380301/218426647-7b099e0b-2ea1-4da2-913f-6dffeb753fcc.png)

![2](https://user-images.githubusercontent.com/71380301/218426656-3cf43eaa-6a53-45a8-8938-164d5e299f4d.png)

![3](https://user-images.githubusercontent.com/71380301/218426659-9e078cd4-d1d4-4c41-9f9a-f767a638b045.png)

![4](https://user-images.githubusercontent.com/71380301/218426666-8095a358-8242-49a6-8465-e0403295011d.png)

![5](https://user-images.githubusercontent.com/71380301/218426675-cb4c948a-189b-45b0-92d3-3610232bad4a.png)

Note : cette banque de données sera votre répertoire pour la création de vos VMs et l'importation de vos fichiers ISOs.

6. Mettez votre iso CentOS 7 sur l'hyperviseur.

![6](https://user-images.githubusercontent.com/71380301/218430230-24ab5da3-2697-41da-998a-f8a2cdb2376b.png)

6. Rendez-vous sur l'onglet machine virtuelle de votre hyperviseur et démarrez la création d'une première machine.
Note : cet étape est à répéter en fonction du nombre de machines que vous avez à installer

![VM1](https://user-images.githubusercontent.com/71380301/218416698-e2615e2d-f138-4bce-8104-71390c7a855d.png)

![Creation](https://user-images.githubusercontent.com/71380301/218416986-05ea5ed6-c67b-40bb-8876-19074fb21992.png)

![NometCompat](https://user-images.githubusercontent.com/71380301/218416996-3deee1c2-a3b9-4a05-952c-06353f0d5d6f.png)

## Tâches techniques (L1) : 

* Installation de VMWare EXSi dans une machine virtuelle
* Lancement de deux machines CentOS à partir de l'hyperviseur
* Mise en place d'un switch virtuel pour la configuration de deux vlans
* Mise en place d'une machine client sur l'hyperviseur
* Mise en place d'une machine serveur sur l'hypervisuer

# Labo 2 : ESXI et vCenter

# Labo 3 : vCenter clusters et iSCSi
