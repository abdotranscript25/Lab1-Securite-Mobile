# LAB 1 : Mise en place du lab (Mobexler + snapshot clean)

## Objectif
Installation et configuration de Mobexler (VM Android pentest) avec accès Internet (NAT) et connexion ADB à une cible Android (émulateur/téléphone).
Ce laboratoire a pour objectif de **préparer un environnement de test complet** pour les analyses de sécurité mobile (Android). 

### Pourquoi ce lab est fondamental ?

| Problème | Solution apportée par ce lab |
|----------|------------------------------|
| Les outils de pentest mobile sont nombreux et complexes à installer | Mobexler est une VM **préconfigurée** avec tous les outils nécessaires |
| Les tests peuvent endommager le système hôte | La VM est **isolée** de votre PC principal |
| Chaque lab modifie la configuration (proxy, certificats, etc.) | Le **snapshot CLEAN** permet de revenir à un état sain en 1 clic |
| Besoin de communiquer avec une cible Android | Configuration **NAT + Host-Only** pour ADB |


## Étapes réalisées

### 1. Téléchargement et import
- Fichier : Mobexler.ova
- Hash SHA256 : `07c40d1456b564313996f8a8bd5402e9ebb825d7b817c5031c52396231ddf188`
- Import dans VirtualBox

### 2. Configuration réseau
| Carte | Mode | IP | Rôle |
|-------|------|-----|------|
| Carte 1 | NAT | 10.0.2.15 | Internet |
| Carte 2 | Host-Only | 192.168.137.10 | ADB / Lab |

<img width="822" height="519" alt="Config_reseaux1" src="https://github.com/user-attachments/assets/5366ee5b-56fa-4001-adb3-b473297ceee2" />
<img width="810" height="516" alt="Config_reseaux2" src="https://github.com/user-attachments/assets/a7bccf50-2943-4346-8c4b-c77f9092ab3e" />
<img width="991" height="567" alt="ip_conf" src="https://github.com/user-attachments/assets/7080b51c-5ea1-40a1-9142-e5d160aa698f" />


### 3. Connexion Réseaux/émulateur

<img width="825" height="591" alt="ping" src="https://github.com/user-attachments/assets/7703e95f-ca09-4575-9628-e462c9cc7221" />
<img width="772" height="633" alt="ping_emul" src="https://github.com/user-attachments/assets/954efb03-167c-4700-ada8-eb2315a8ccec" />


### 4. Connexion ADB
- Cible : Genymotion (émulateur Android)
- IP : 192.168.137.101
- Commande : `adb connect 192.168.137.101:5555`
- Commande pour vérifier : `adb devices`

<img width="1486" height="835" alt="adb1" src="https://github.com/user-attachments/assets/17d6541f-7331-4cae-83ce-36b1b7bb8393" />
<img width="625" height="579" alt="adb2" src="https://github.com/user-attachments/assets/1e06dcbf-908e-4be9-b10c-0a18d7705275" />


### 4. Snapshot CLEAN
- Nom : `CLEAN_BASELINE`
- Description : Import OK, NAT+Host-Only OK, ADB connecté . Lab1 vérifier

<img width="961" height="683" alt="Screenchot_Mobexler" src="https://github.com/user-attachments/assets/bd6219f7-eaaf-49ee-9708-92c1f8690a91" />


## Vérifications finales
- [x] Accès Internet (ping 8.8.8.8 OK)
- [x] Interface Host-Only active
- [x] ADB connecté à la cible
- [x] Snapshot créé

## Auteur
El Hachimi Abdelhamid

## Date
2026-04-17
