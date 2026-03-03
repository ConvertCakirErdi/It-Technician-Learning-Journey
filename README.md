# It-Technician-Learning-Journey
Journal Technique de progression - Reconversion Technicien Informatique


## Contexte

Dans le cadre de ma reconversion professionnelle vers le métier de Technicien Informatique, je réalise un apprentissage structuré et progressif sur environnement virtuel (VirtualBox – Windows 11).

## Objectifs :

Intégrer une alternance en tant que Technicien Informatique afin de consolider ces compétences en environnement professionnel et évoluer à terme vers l’administration système et la cybersécurité.


Maîtriser les fondamentaux systèmes, réseaux, sécurité et automatisation avant intégration en alternance.

Toutes les manipulations décrites ci-dessous ont été réalisées sur machine virtuelle dédiée.


## 1. Maîtrise du système de fichiers Windows

# Navigation et structure

Utilisation de PowerShell pour comprendre l’arborescence Windows et manipuler les chemins :

Set-Location C:\

Compétences développées :

Compréhension de la racine système (C:)

Maîtrise des chemins absolus.

Organisation d’un espace de travail structuré.


# Création d’un environnement de test :

New-Item -ItemType Directory -Path C:\LAB\FichiersTest -Force
Set-Content -Path C:\LAB\FichiersTest\note.txt -Value "Hello LAB"
Test-Path C:\LAB\FichiersTest\note.txt
Get-ChildItem C:\LAB\FichiersTest

# Compétences acquises :

Création automatisée de dossiers

Génération de fichiers par script

Vérification de l’existence d’un chemin

Lecture structurée d’un répertoire



## 2. Gestion des utilisateurs et des privilèges

Audit des comptes locaux via commande 

net user

# Compétences :

Identification des comptes système

Compréhension des comptes locaux vs comptes système



# Création d’un utilisateur

net user Stagiaire3 P@ssw0rd! /add

# Compétences :

Création d’un compte via ligne de commande

Respect de la syntaxe

Automatisation de la gestion des utilisateurs



# Gestion des groupes et privilèges

net localgroup Utilisateurs Stagiaire3 /add
net localgroup Administrateurs Stagiaire3 /add

# Compétences :

Attribution de privilèges par groupes

Compréhension du principe du moindre privilège

Gestion structurée des accès



## 3. Gestion avancée des permissions NTFS (ACL)

Lecture des permissions existantes

Get-Acl "C:\LAB\Partage_PowerShell"

# Compétences :

Lecture des ACL

Identification des propriétaires

Analyse des règles d’accès



# Création d’une règle d’accès personnalisée

$rule = New-Object System.Security.AccessControl.FileSystemAccessRule("Stagiaire3","Read","Allow")

# Compréhension :

Création d’une ACE (Access Control Entry)

Attribution de droits spécifiques (Read, Modify, FullControl)



# Application des permissions

$acl = Get-Acl "C:\LAB\Partage_PowerShell"
$acl.AddAccessRule($rule)
Set-Acl "C:\LAB\Partage_PowerShell" $acl

# Compétences :

Modification et réécriture d’ACL

Test des permissions par changement de session

Validation de la sécurité appliquée



## 4. Configuration et diagnostic réseau

Analyse de la configuration réseau

ipconfig /all
Get-NetAdapter
Get-NetIPAddress

# Compétences :

Lecture des paramètres IPv4

Identification interface réseau

Compréhension DHCP vs IP statique



# Tests de connectivité

ping 8.8.8.8
ping google.com
nslookup google.com

# Méthode structurée de diagnostic :

1. Tester la pile locale


2. Tester la passerelle


3. Tester la résolution DNS



# Configuration IP statique

New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.56.10 -PrefixLength 24 -DefaultGateway 192.168.56.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 8.8.8.8

# Compétences :

Configuration IP manuelle

Gestion DNS

Retour en DHCP



## 5. Installation et gestion des applications

Gestion via Winget

winget search notepad++
winget install Notepad++.Notepad++
winget upgrade --all
winget uninstall notepad++

# Compétences :

Utilisation du gestionnaire de paquets natif

Mise à jour centralisée

Désinstallation automatisée


# Gestion via Chocolatey

choco install vlc -y
choco upgrade all -y
choco uninstall vlc -y

# Compétences :

Installation silencieuse

Déploiement automatisé

Gestion logicielle à grande échelle



## 6. Sauvegarde et continuité de service

Création d’un point de restauration

Protection système activée et point de restauration créé avant modification majeure.

# Compétence :

Gestion préventive des risques système



# Script de sauvegarde PowerShell

$source = "C:\LAB"
$destination = "D:\Sauvegarde_" + (Get-Date -Format "yyyyMMdd-HHmmss")
New-Item -ItemType Directory -Path $destination -Force
Copy-Item -Path "$source\*" -Destination $destination -Recurse
Write-Host "Sauvegarde terminée"

# Compétences :

Automatisation d’une sauvegarde

Création d’archives horodatées

Notion de stratégie de continuité



# Découverte de Veeam Agent

Sauvegarde de fichiers et dossiers

Compréhension de la règle 3-2-1

Importance du test de restauration



### 7. Diagnostic et maintenance système

Analyse des performances

Get-Process | Sort-Object CPU -Descending | Select-Object -First 5
Get-Counter '\Memory\Available MBytes'

# Compétences :

Identification des processus gourmands

Vérification mémoire disponible



# Vérification intégrité Windows

sfc /scannow
DISM /Online /Cleanup-Image /RestoreHealth

# Compétences :

Analyse des fichiers système

Réparation de l’image Windows



# Lecture des journaux système

Get-EventLog -LogName System -Newest 10

# Compétences :

Lecture des événements critiques

Diagnostic structuré basé sur les logs



## Compétences consolidées :

Administration Windows poste client

PowerShell opérationnel

Gestion utilisateurs et groupes

Permissions NTFS

Diagnostic réseau

Installation et déploiement logiciel

Sauvegarde et continuité de service

Méthodologie de dépannage


### Démarche professionnelle

Environnement de test isolé (VirtualBox)

Documentation structurée

Automatisation progressive des tâches

Validation par tests systématiques

Approche méthodique du diagnostic

