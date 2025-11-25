# Webserv

Webserv est une implémentation légère d’un serveur HTTP écrit en C++, conçue pour respecter les spécifications essentielles du protocole HTTP/1.1.
Il gère plusieurs connexions simultanées sans threading, en s’appuyant exclusivement sur un modèle basé sur la multiplexation d’évènements

## Fonctionnalités

* Support HTTP/1.1
* Méthodes : GET, POST, DELETE
* Configuration personnalisable via un fichier .conf
* Gestion du CGI (exécution de scripts externes)
* Pages d’erreur personnalisées
* Routing configurable (redirections, index, autoindex…)

## Technologies utilisées

* C++98
* poll() ou équivalent pour la gestion des connexions
* Sockets Unix
* Parsing et exécution de CGI

## Lancer le projet

```bash
make
./webserv config.conf
```

## Objectif du projet

L’objectif de Webserv est de comprendre le fonctionnement interne d’un serveur web : sockets, parsing HTTP, gestion non bloquante, multiplexage, et exécution de scripts.

Projet réalisé en collaboration avec : [Ozturk Ozdemir](https://github.com/ozkainry) et [Victor Nieto Juan](https://github.com/VinyBoy)