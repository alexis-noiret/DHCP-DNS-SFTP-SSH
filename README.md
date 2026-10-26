# 🔐 Infrastructure Réseau Sécurisée (DHCP, DNS, SSH, SFTP)

![Linux](https://img.shields.io/badge/Linux-Debian%2FUbuntu-blue)
![Domain](https://img.shields.io/badge/Domain-Network%20Security-red)
![Level](https://img.shields.io/badge/Level-Intermediate%2B-orange)

> Infrastructure Linux mono‑serveur reproduisant un socle réseau d’entreprise avec **déploiement, durcissement et validation** de services critiques.

---

## 📋 Présentation

Conception et mise en œuvre d’une plateforme réseau intégrant **DHCP, DNS, SSH et SFTP**, avec contrôles de sécurité appliqués (hardening SSH, cloisonnement SFTP, réduction de surface d’attaque) et **tests de validation fonctionnelle**.

Objectif : démontrer des compétences opérationnelles en **administration système**, **sécurité des services** et **diagnostic réseau**.

---

## 🧩 Périmètre technique

* OS : Debian / Ubuntu
* DHCP : ISC DHCP Server
* DNS : Bind9
* Accès distant : OpenSSH
* Transfert sécurisé : SFTP (internal-sftp)

---

## ✅ Réalisations clés

* Déploiement d’un **serveur DHCP** avec plage d’adresses et options réseau (gateway, DNS)
* Mise en place d’un **DNS local (Bind9)** avec zones et résolution interne
* Configuration d’un accès **SSH durci** (suppression auth. par mot de passe, root désactivé)
* Implémentation d’un **SFTP cloisonné (chroot)** sans accès shell
* Validation par tests : connectivité, résolution, accès distant, transfert

---

## 🔒 Contrôles de sécurité implémentés

* Désactivation de `PermitRootLogin`
* Désactivation de `PasswordAuthentication`
* Utilisation d’authentification par **clé SSH**
* Isolation SFTP via **chroot + internal-sftp**
* Restriction des capacités (pas de forwarding TCP/X11)
* Réduction de la surface d’exposition réseau

---

## 🏗️ Architecture

```mermaid
graph TD
    Client -->|DHCP| Server
    Client -->|DNS| Server
    Client -->|SSH/SFTP| Server
```

* Serveur unique hébergeant les services
* Clients configurés dynamiquement
* Résolution interne via DNS local

---

## 🔧 Extraits de configuration

### DHCP

```conf
subnet 192.168.1.0 netmask 255.255.255.0 {
  range 192.168.1.100 192.168.1.200;
  option routers 192.168.1.1;
  option domain-name-servers 192.168.1.10;
}
```

### SSH (hardening)

```conf
PermitRootLogin no
PasswordAuthentication no
```

### SFTP (sandbox utilisateur)

```conf
Match User sftpuser
  ChrootDirectory /home/sftpuser
  ForceCommand internal-sftp
  AllowTcpForwarding no
  X11Forwarding no
```

---

## 🧪 Validation / Tests

* Attribution IP dynamique : `ip a`
* Résolution DNS : `nslookup`, `dig`
* Accès distant sécurisé : `ssh user@host`
* Transfert sécurisé : `sftp user@host`

---

## ⚠️ Limites

* Architecture mono‑nœud (pas de redondance)
* Absence de supervision (SIEM / IDS non intégrés)
* DNS limité à un contexte local

---

## 🧠 Compétences démontrées

* Administration Linux (services, configuration système)
* Réseaux (DHCP, DNS, routage basique)
* Sécurité des accès (SSH hardening, isolation SFTP)
* Diagnostic réseau et validation
* Lecture et modification de fichiers de configuration critiques

---

## 💼 Valeur pour un contexte professionnel

Ce projet illustre la capacité à :

* Déployer rapidement une **infrastructure réseau fonctionnelle**
* Appliquer des **mesures de sécurité concrètes** sur des services exposés
* Comprendre les interactions entre services réseau
* Produire une configuration **reproductible et maintenable**

---

## 📁 Structure du dépôt

```
.
├── dhcp,dns,sftp et ssh.pdf
├── README.md
```

---

## 📖 Documentation

Le PDF associé contient :

* Procédures complètes
* Configurations détaillées
* Captures et validations

---

## 👤 Auteur

**Alexis Noiret** — Bachelor IT Cybersécurité, La Plateforme

- Portfolio : [alexis-noiret.students-laplateforme.io](https://alexis-noiret.students-laplateforme.io)
- GitHub : [github.com/alexis-noiret](https://github.com/alexis-noiret)
