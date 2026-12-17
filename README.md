# Fleetman sur Kubernetes (kubeadm)

Déploiement de l'application Fleetman (suivi de camions sur une carte) sur un cluster Kubernetes monté avec kubeadm : 1 control plane et 2 workers, sur trois machines virtuelles.

Projet d'école SUPINFO (4KUBE) réalisé en équipe de 3, du 4 au 13 décembre 2026.

## Ce que fait le projet

- 6 composants déployés : position-simulator, queue (ActiveMQ), position-tracker, api-gateway, web-app (nginx), MongoDB.
- MongoDB stocke ses données sur un volume NFS hébergé par le control plane.
- 2 copies de web-app, api-gateway et position-tracker, imposées sur des workers différents.
- Isolation réseau avec des NetworkPolicies (tout refusé, 5 flux autorisés).
- Testé : arrêt brutal d'un worker, l'application revient seule.

![Architecture](docs/architecture.png)

## Prérequis

- 3 machines (ou VM) Ubuntu Server 24.04, avec IP fixes et résolution de noms entre elles (`/etc/hosts`).
- Kubernetes 1.36 installé avec kubeadm, containerd 2.x, swap désactivé.
- Calico comme plugin réseau (fichier `cluster/calico-installation.yaml`, pod CIDR `10.244.0.0/16`).
- Un serveur NFS sur le control plane :
  ```bash
  sudo apt install -y nfs-kernel-server
  sudo mkdir -p /srv/nfs/fleetman-mongo
  echo "/srv/nfs/fleetman-mongo 192.168.128.0/24(rw,sync,no_subtree_check,no_root_squash)" | sudo tee -a /etc/exports
  sudo exportfs -ra
  sudo systemctl enable --now nfs-server
  ```
  Adapter le sous-réseau au tien. Installer `nfs-common` sur chaque nœud.
- Le nom `k8s-cp` doit être résolu par tous les nœuds (c'est le serveur NFS déclaré dans `manifests/trucks-mongodb.yaml`).

## Déployer

```bash
# 1. Réseau des pods (une seule fois, après kubeadm init)
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/tigera-operator.yaml
kubectl apply -f cluster/calico-installation.yaml

# 2. Application
kubectl apply -f manifests/
kubectl get pods -n fleetman -w
```

Le démarrage des applications Java peut prendre une à deux minutes. Si la web-app affiche `host not found in upstream "trucks-api-gateway"`, recréer ses pods une fois la passerelle prête :

```bash
kubectl delete pod -l app=web-app -n fleetman
```

## Tester

Application : `http://<IP-d-un-worker>:30080`

État du cluster :
```bash
kubectl get nodes -o wide
kubectl get deploy,pods,svc -n fleetman -o wide
```

Persistance de MongoDB : supprimer le pod puis vérifier que les trajets sont toujours là.
```bash
kubectl delete pod -l app=mongodb -n fleetman
```

Isolation réseau : un pod quelconque ne doit pas pouvoir joindre MongoDB (le résultat attendu est un timeout).
```bash
kubectl run intrus --rm -it --restart=Never -n fleetman --image=busybox:1.36 -- nc -zv -w 3 trucks-mongodb 27017
```

Panne d'un worker : éteindre brutalement le worker qui porte MongoDB (Power Off de la VM, pas un arrêt propre), puis observer.
```bash
kubectl get nodes -w
kubectl get pods -n fleetman -o wide -w
```
Résultat obtenu : nœud NotReady après environ une minute, pods recréés sur l'autre worker, trajets conservés. Quelques requêtes échouent pendant 40 à 50 secondes. Après avoir rallumé le worker :
```bash
kubectl rollout restart deployment trucks-web-app trucks-api-gateway trucks-position-tracker -n fleetman
```

## Contenu du dépôt

```
.
├── README.md
├── .gitignore
├── cluster/
│   └── calico-installation.yaml
├── manifests/
│   ├── 00-namespace.yaml
│   ├── 01-config.yaml
│   ├── 70-network-policies.yaml
│   ├── trucks-queue.yaml
│   ├── trucks-position-simulator.yaml
│   ├── trucks-position-tracker.yaml
│   ├── trucks-api-gateway.yaml
│   ├── trucks-web-app.yaml
│   └── trucks-mongodb.yaml
└── docs/
    ├── architecture.png
    ├── 01-cluster.png
    ├── ...
    └── Rapport_deploiement_Fleetman.pdf   (optionnel)
```

## Limites connues

- Le NFS est sur le control plane : s'il tombe, MongoDB perd son stockage.
- MongoDB 3.6 sans authentification, acceptable dans un réseau isolé de test, pas en production.
- Kubernetes ne rééquilibre pas les pods au retour d'un worker.

## Crédits

Application Fleetman et images `supinfo4kube/*` fournies par l'énoncé du projet. Manifests écrits par l'équipe, avec l'aide d'un assistant IA pour certaines modifications (volume NFS, répartition des copies, NetworkPolicies, limites mémoire).
