<p align="center"><img src="screenshots/banniere.svg" alt="Mini SOC avec Wazuh" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Wazuh-4.14.12-005571" alt="Wazuh">
  <img src="https://img.shields.io/badge/Ubuntu-24.04-E95420" alt="Ubuntu">
  <img src="https://img.shields.io/badge/Debian-13-A81D33" alt="Debian">
  <img src="https://img.shields.io/badge/Windows-Sysmon-0078D4" alt="Windows">
  <img src="https://img.shields.io/badge/VirtualBox-lab-183A61" alt="VirtualBox">
  <img src="https://img.shields.io/badge/SIEM-d%C3%A9tection-6F42C1" alt="SIEM">
  <img src="https://img.shields.io/badge/XDR-Active%20Response-8A2BE2" alt="XDR">
  <img src="https://img.shields.io/badge/MITRE%20ATT%26CK-T1110-C0392B" alt="MITRE">
  <img src="https://img.shields.io/badge/License-MIT-yellow" alt="License MIT">
</p>

# Mini SOC avec Wazuh

Un petit SOC monté sur mon PC pour comprendre, en pratiquant, ce qui se passe entre le moment où quelqu'un attaque une machine et le moment où un analyste le voit.

J'ai surveillé une machine Linux et un poste Windows, simulé des actions suspectes, lu les alertes et fait bloquer automatiquement une adresse attaquante.

## Ce que le lab sait faire

- Détecter une force brute SSH et la relier à MITRE ATT&CK (T1110)
- Bloquer l'IP source avec l'Active Response
- Signaler la création, la modification et la suppression d'un fichier surveillé (FIM)
- Appliquer une règle de détection que j'ai écrite
- Détecter sous Windows un échec de connexion, la création d'un compte et son ajout aux Administrateurs
- Repérer une commande PowerShell encodée grâce à Sysmon

## Architecture

```mermaid
flowchart LR
    A["Cible Debian 13<br>agent Wazuh<br>192.168.56.20"] -->|événements, 1514/tcp| S["Serveur Ubuntu 24.04<br>wazuh-manager<br>192.168.56.10"]
    W["Poste Windows<br>agent + Sysmon<br>192.168.56.1"] -->|événements, 1514/tcp| S
    W -.->|attaque SSH| A
```

| Machine | Rôle | Ressources |
|---|---|---|
| `wazuh-serveur` | Analyse et alertes | VM, 4 Go de RAM, disque 35 Go |
| `wazuh-cible` | Machine attaquée | VM, clone Debian en mode texte |
| Mon PC Windows | Attaquant, puis poste surveillé | Machine hôte, 8 Go de RAM |

Outils : Wazuh 4.14.12, Sysmon 15.31, VirtualBox (réseaux NAT et privé hôte).

**À savoir :** il n'y a pas de dashboard dans la version finale. Mon PC n'arrivait plus à démarrer l'indexer, j'ai donc gardé le manager et analysé les alertes en ligne de commande (`alerts.log` et `alerts.json`).

## 1. Mise en place

Chaque VM a une carte NAT pour Internet et une carte sur le réseau privé hôte.

![Réseau du serveur](screenshots/01-reseau-serveur.png)
![Réseau et SSH de la cible](screenshots/02-reseau-cible.png)

Le serveur a été installé avec l'assistant officiel :

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a -i -o
```

`-a` installe tous les composants, `-i` ignore le contrôle du matériel (ma VM est sous les recommandations) et `-o` écrase une tentative précédente.

![Installation](screenshots/03-installation.png)

Puis l'agent sur la cible :

```bash
sudo WAZUH_MANAGER='192.168.56.10' dpkg -i ./wazuh-agent.deb
sudo systemctl enable --now wazuh-agent
```

![Agent actif vu du serveur](screenshots/08-agent-actif.png)
![Agent connecté](screenshots/09-agent-connecte.png)

## 2. Force brute SSH

Depuis Windows, quelques essais à la main puis une boucle de connexions avec un utilisateur qui n'existe pas :

```powershell
1..12 | ForEach-Object { ssh -o BatchMode=yes -o ConnectTimeout=10 intrus@192.168.56.20 }
```

La boucle ne teste aucun mot de passe (`BatchMode`) : elle reproduit des connexions répétées.

![Essais manuels](screenshots/10-attaque-manuelle.png)
![Boucle](screenshots/13-attaque-boucle.png)

Chaque essai isolé déclenche la règle **5710** (niveau 5). Quand ils se répètent, Wazuh les corrèle et lève la **5712** (niveau 10).

![Alertes 5710](screenshots/11-alertes-5710.png)
![Comptage par règle](screenshots/12-comptage-regles.png)
![Alerte 5712](screenshots/14-alerte-5712.png)
![Correspondance MITRE](screenshots/15-mitre.png)

## 3. Réponse automatique

Ajouté à `ossec.conf` sur le serveur :

```xml
<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5712</rules_id>
  <timeout>180</timeout>
</active-response>
```

![Configuration](screenshots/16-config-active-response.png)

Résultat : une règle `DROP` sur l'IP attaquante, posée par l'agent sans intervention de ma part.

![Blocage](screenshots/17-blocage.png)

## 4. Rapport d'incident

**Titre :** force brute SSH sur `wazuh-cible` (exercice)
**Date :** 29/12/2026
**Gravité :** niveau 10 (règle 5712)

**Résumé.** Des connexions SSH répétées avec le compte inexistant `intrus` ont visé la cible depuis `192.168.56.1`. Wazuh a détecté la force brute et bloqué l'adresse.

**Chronologie**

| Heure (UTC) | Événement |
|---|---|
| 20:05:42 à 20:05:43 | Série de `Invalid user intrus` dans les journaux de la cible |
| 20:05:44 | L'agent exécute `firewall-drop` (21:05:44, heure locale) |
| 20:05:46 | Horodatage de l'alerte 5712 côté serveur |

Les deux secondes d'écart entre le blocage et l'alerte viennent probablement d'un décalage d'horloge entre les VM.

| Question | Réponse |
|---|---|
| Qui / d'où | `192.168.56.1` |
| Quoi | Force brute SSH, T1110, tactique Credential Access |
| Cible | `wazuh-cible`, port 22 |
| Réussite | Non avec `intrus` : ce compte n'existe pas |
| Réaction | IP bloquée par `iptables`, durée configurée de 180 s |

**Recommandations**

1. Authentification SSH par clé et mots de passe désactivés.
2. Limiter SSH aux adresses d'administration.
3. Conserver `PerSourcePenalties` d'OpenSSH (je l'ai désactivé uniquement pour ce test).
4. Prévoir une liste blanche avant de bloquer automatiquement, pour ne pas se couper soi-même.

## 5. Intégrité des fichiers (FIM)

Sur la cible :

```xml
<syscheck>
  <directories realtime="yes" check_all="yes" report_changes="yes">/home/hamza/surveille</directories>
</syscheck>
```

J'ai créé, modifié puis supprimé `secret.txt` : règles **554**, **550** et **553**. Sur la modification, on voit le changement de taille et d'empreintes.

![Configuration FIM](screenshots/18-config-fim.png)
![Alertes FIM](screenshots/19-alertes-fim.png)

## 6. Règle personnalisée

Le compte `admin` est une cible classique, je voulais qu'il ressorte davantage :

```xml
<group name="local,sshd,">
  <rule id="100100" level="12">
    <if_sid>5710</if_sid>
    <match>user admin </match>
    <description>Tentative SSH avec le compte admin</description>
    <mitre><id>T1110</id></mitre>
  </rule>
</group>
```

Vérifiée avec `wazuh-analysisd -t` avant de redémarrer le manager.

![Règle et alerte](screenshots/20-regle-perso.png)
![Tentative avec admin](screenshots/21-tentative-admin.png)

## 7. Windows et Sysmon

J'ai installé l'agent et Sysmon sur mon PC, puis demandé à l'agent de lire le journal `Microsoft-Windows-Sysmon/Operational`.

![Sysmon installé](screenshots/22-sysmon-installe.png)
![Trois agents](screenshots/23-agent-windows.png)

Test avec un compte désactivé, supprimé juste après :

| Événement Windows | Règle | Niveau | Signification |
|---|---|---|---|
| 4625 | 60122 | 5 | Échec de connexion |
| 4720 | 60109 | 8 | Compte créé |
| 4732 | 60154 | 12 | Groupe Administrateurs modifié |

![Alertes Windows](screenshots/24-alertes-windows.png)

Ensuite, `whoami` lancé en Base64 avec `powershell -EncodedCommand`. Grâce à la ligne de commande fournie par Sysmon, la règle **92057** (niveau 12) s'est déclenchée.

![Alerte Sysmon](screenshots/25-alerte-sysmon.png)

## Les problèmes rencontrés

C'est la partie qui m'a le plus appris.

| Problème | Ce que j'ai trouvé | Ce que j'ai fait |
|---|---|---|
| L'indexer ne démarrait pas, CPU figé (`soft lockup`) | PC limité, hyperviseur Windows actif (cause probable) | Délai systemd porté à 900 s, ce qui a permis l'installation |
| Services en échec quelques jours après | Disque plein à 100 % | `du` : 22 Go pour la détection de vulnérabilités. Module désactivé, données supprimées, retour à 32 % |
| L'indexer échouait encore | Toujours trop lent | Indexer, Filebeat et dashboard désactivés |

![Disque plein](screenshots/04-disque-plein.png)
![Analyse du disque](screenshots/05-analyse-disque.png)
![Échec de l'indexer](screenshots/06-indexer-timeout.png)
![Manager seul](screenshots/07-manager-actif.png)

## Limites et suite

- Pas de dashboard ni de recherche dans l'indexer.
- Réponse automatique testée sur un seul scénario, sous Linux.
- Attaques simulées, sur un réseau isolé.
- À faire avec une machine plus puissante : dashboard, détection de vulnérabilités, audit de configuration (SCA), notifications.

*Projet réalisé à des fins d'apprentissage. Ne testez ces manipulations que sur vos propres machines.*
