# Troubleshooting DNS exercice 1
* Auteur : Lucas Schenkel
* Date : 21/11/2025

# 1 Bug Report
* Retour d'utilisateurs : problèmes d'accès à Internet 
* La simulation de la navigation sur Internet via la commande "ping google.com" ne fonctionne pas 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4f406d67-d4ff-4d43-a5ce-63e1a3c70c19" />


# 2 Collecte des symptômes
* Les pings vers google.com renvoient un message d''erreur : "mauvaise adresse"
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4f406d67-d4ff-4d43-a5ce-63e1a3c70c19" />

* Les requêtes "dig google.com" renvoient une réponse de refus
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f416893f-6eaa-4932-a6d4-3b31186980c8" />

* Wireshark permet de voir que toutes les requêtes DNS sont refusées
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/37ceee32-d9e7-4813-bc5e-9f94a8f5596f" />

* La connectivité entre appareils au sein du réseau fonctionne 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a41bcdf3-97c0-4b0c-ae34-b66e922eb300" />


# 3 Identification et description du problème
-La connectivité entre machines du réseau fonctionne : le problème ne vient pas du DHDCP

* Les tentatives d'accès à Internet via la commande "ping" renvoient "bad address" :
le problème vient du serveur DNS.

En consultant le fichier /etc/bind/named.conf, on voit ceci :
options { directory "/var/cache/bind"; allow-recursion { 192.168.1.0/24; 127.0.0.1/32; }; // Configure the IPs to listen on here. listen-on { any; }; listen-on-v6 { none; }; pid-file "/var/run/named/named.pid"; allow-transfer { none; }; dnssec-validation no; }; zone "." IN { type hint; file "/usr/share/dns/root.hints"; }; zone "woodytoys.lab" IN { type forward; forwarders{192.168.0.3;}; }; zone "0.168.192.in-addr.arpa" IN { type forward; forwarders{192.168.0.3;}; };

Le problème vient de la section "allow-recursion { 192.168.1.0/24; 127.0.0.1/32; };" qui n'autorise pas la résolution récursive dans le réseau donné.


# 4 Proposition de solution
Il faut ajouter le réseau 192.168.0.0/24 comme ceci : allow-recursion { 192.168.1.0/24; 192.168.0.0/24; 127.0.0.1/32; };
Après avoir redémarré le serveur, le problème est résolu
<img width="799" height="489" alt="image" src="https://github.com/user-attachments/assets/571ca323-ed9f-403a-8b18-aa382fa66814" />
