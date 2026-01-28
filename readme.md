# Projet HAProxy & Serveurs Web – Ansible

## Contexte

Ce projet a été réalisé dans le but de découvrir et mettre en pratique l’automatisation d’une infrastructure web à l’aide d’Ansible.

L’infrastructure déployée comprend :
- Deux serveurs web Nginx
- Un load balancer HAProxy
- Une machine d’administration Ansible

L’ensemble de la configuration est automatisé, sans intervention manuelle sur les serveurs.


##Architecture

Client
|
v
HAProxy (lb1)
| |
v v
web1 web2

yaml
Copier le code

- Le client accède au site via l’adresse IP du serveur HAProxy
- HAProxy répartit les requêtes HTTP entre `web1` et `web2`
- Si un serveur web tombe, le service reste disponible

---

## Machines utilisées

| Nom | Rôle |
|----|----|
| ansible-controller | Machine de gestion Ansible |
| lb1 | Load balancer HAProxy |
| web1 | Serveur web Nginx |
| web2 | Serveur web Nginx |

---

## Technologies utilisées

- OS : Ubuntu Server 22.04
- Ansible
- Nginx
- HAProxy
- Git

---

## Structure du projet
haproxy-project/
├── inventories/
│ └── production/
│ └── hosts
├── playbooks/
│ ├── site.yml
│ ├── common.yml
│ ├── web.yml
│ └── lb.yml
├── roles/
│ ├── common/
│ ├── webserver/
│ └── haproxy/
├── group_vars/
└── README.md

yaml
Copier le code

---

## Déploiement

### Tester la connexion aux machines

```bash
ansible all -i inventories/production/hosts -m ping
Lancer le déploiement complet
bash
Copier le code
ansible-playbook -i inventories/production/hosts playbooks/site.yml
🧪 Tests réalisés
Accès au site web
Depuis un navigateur :

cpp
Copier le code
http://IP_DU_SERVEUR_LB1
Test du load balancing
Rafraîchir la page plusieurs fois

Le nom du serveur (web1 ou web2) change

Test de tolérance à la panne
Arrêter Nginx sur un serveur web :

bash
Copier le code
sudo systemctl stop nginx
Le site reste accessible via l’autre serveur.
# TP-ansible
