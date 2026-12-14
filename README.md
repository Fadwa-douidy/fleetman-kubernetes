## Auteurs
- BEN HAJ SALAH Yasmine
- CHOUCHANE Chifa
- DOUIDY Fadwa
Fleetman
Déploiement d’une Application Microservices sur Kubernetes
 1. Présentation du Projet

Ce mini-projet consiste à déployer sur un cluster Kubernetes une application distribuée permettant de suivre en temps réel une flotte de véhicules effectuant des livraisons.

L’application repose sur une architecture microservices utilisant :

Spring Boot

ActiveMQ

MongoDB

Kubernetes

Communication REST + Messaging
2. Architecture Globale
🔷 Vue d’ensemble de l’architecture
                               ┌────────────────────┐
                               │    Utilisateur             │
                               │   (Navigateur)             │
                               └─────────┬──────────┘
                                         │ HTTP
                                         ▼
                           ┌──────────────────────────┐
                           │   fleetman-web-app                 │
                           │   (Service NodePort)               │
                           └─────────┬────────────────┘
                                         │ /api
                                         ▼
                           ┌──────────────────────────┐
                           │   fleetman-api-gateway             │
                           │      (ClusterIP)                   │
                           └─────────┬────────────────┘
                                     │ REST
                                     ▼
                           ┌──────────────────────────┐
                           │ fleetman-position-tracker          │
                           │      (ClusterIP)                   │
                           └─────────┬────────────────┘
                                         │
                   ┌───────────────┴─────────────────┐
                   │                                             │
                   ▼                                             ▼
        ┌────────────────────┐              ┌────────────────────┐
        │   fleetman-queue           │              │      MongoDB              │
        │    (ActiveMQ)              │              │   (Persistent DB)         │
        └─────────┬──────────┘              └────────────────────┘
                      │
                      ▼
        ┌──────────────────────────┐
        │ fleetman-position-                 │
        │      simulator                     │
        └──────────────────────────┘

Relations entre les composants
  1/ MongoDB:Stockage persistant des positions
    Utilisé par :
             =>fleetman-position-tracker
             =>fleetman-api-gateway

  2/ fleetman-queue (ActiveMQ):Broker de messages (AMQP)
     Utilisé par :
             =>fleetman-position-simulator (producteur)
             =>fleetman-position-tracker (consommateur)

  3/ fleetman-position-simulator:
      -Génère des positions fictives
      -Envoie les messages vers ActiveMQ
 
   4/ fleetman-position-tracker:
       -Consomme les messages
       -Stocke les données dans MongoDB
       -Expose une API REST

   5/ fleetman-api-gateway:
       -Point d’entrée backend
       -Centralise les appels vers le tracker

   6/ fleetman-web-app:
        -Interface utilisateur
        -Appelle l’API Gateway
        -Exposée via NodePort

Déploiement
🔹 Prérequis

Cluster Kubernetes (1 Master + 2 Workers)

kubectl configuré

StorageClass par défaut

🔹 Ordre de déploiement
# 1. Namespace
kubectl apply -f namespace.yaml

# 2. Base de données
kubectl apply -f PersistentVolumeClaim.yaml
kubectl apply -f MongoDB_deploy.yaml
kubectl apply -f mongoDB_service.yaml

# 3. ActiveMQ
kubectl apply -f fleetman-queue_deploy.yaml
kubectl apply -f fleetman-queue_service.yaml

# 4. Simulator
kubectl apply -f fleetman-position-simulator_deploy.yaml
kubectl apply -f fleetman-position-simulator_service.yaml

# 5. Tracker
kubectl apply -f fleetman-position-tracker_deploy.yaml
kubectl apply -f fleetman-position-tracker_service.yaml

# 6. API Gateway
kubectl apply -f fleetman-api-gateway_deploy.yaml
kubectl apply -f fleetman-api-gateway_service.yaml

# 7. Web App
kubectl apply -f fleetman-web-app_deploy.yaml
kubectl apply -f fleetman-web-app_service.yaml
 Vérification
kubectl get pods -n fleetman
kubectl get svc -n fleetman
kubectl get deployments -n fleetman
kubectl get pvc -n fleetman
kubectl get all -n fleetman
 Explication technique importante
🔹 Pourquoi un PVC pour MongoDB ?
Garantit la persistance des données
Les données survivent au redémarrage du pod
Conforme aux bonnes pratiques Kubernetes
🔹 Pourquoi ClusterIP ?
Tous les services internes utilisent ClusterIP :
Isolation réseau
Sécurité
Communication interne via DNS
Format DNS :
<service>.<namespace>.svc.cluster.local
🔹 Pourquoi NodePort pour la Web App ?
Permet un accès externe sans Ingress
Exigence du projet

Flux de données
Simulator → ActiveMQ
ActiveMQ → Tracker
Tracker → MongoDB
API Gateway → Tracker
Web App → API Gateway
Utilisateur → Web App

 Accès à l'application
kubectl get nodes -o wide
kubectl get svc -n fleetman

Accès :
http://<IP_WORKER>:<NODE_PORT>

 Dépannage
Vérifier les logs
kubectl logs <pod> -n fleetman
Vérifier la connectivité
kubectl exec -it <pod> -n fleetman -- nc -zv fleetman-queue 61616
Redémarrer un composant
kubectl rollout restart deploy/fleetman-queue -n fleetman