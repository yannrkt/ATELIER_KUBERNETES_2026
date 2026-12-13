# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :**Boultache Yann
**Groupe :**Groupe de Boultache Yann

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > La commande affiche 3 nœuds : un master (k3d-lab-server-0) qui administre le cluster Kubernetes et deux workers (k3d-lab-agent-0 et k3d-lab-agent-1) qui exécutent les applications.

2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >La commande affiche 4 conteneurs Docker : le master, les deux workers et le load balancer. Dans k3d, un nœud Kubernetes est concrètement un conteneur Docker exécutant k3s. Le load balancer permet d'accéder au cluster, mais n'est pas un nœud Kubernetes.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   >> La commande kubectl create deployment crée un Deployment, qui crée à son tour un ReplicaSet et un Pod exécutant Nginx. La commande kubectl expose crée ensuite un Service de type ClusterIP permettant d'accéder à l'application.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Après la suppression du pod , Kubernetes a automatiquement créé un nouveau pod. Le ReplicaSet maintient le nombre de réplicas demandé par le Deployment, qui est de 1. C'est le mécanisme d'auto-réparation de Kubernetes.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non, le message personnalisé a disparu et la page Nginx originale est revenue. La modification du fichier index.html était stockée dans le système de fichiers du conteneur supprimé. Kubernetes a recréé un nouveau pod à partir de l'image Nginx originale, sans conserver cette modification.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Le port-forward établit un tunnel vers un pod précis, même lorsqu'on utilise un Service. Lorsque ce pod est supprimé, le tunnel est interrompu. Il faut relancer la commande pour établir une connexion vers le nouveau pod.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > La commande kubectl create permet de créer une ressource Kubernetes et échoue généralement si elle existe déjà. La commande kubectl apply permet de créer ou de mettre à jour une ressource à partir d'une configuration déclarative, notamment un fichier YAML.

8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le selector permet au Service d'identifier les pods auxquels il doit transmettre le trafic grâce à leurs labels. Si aucun pod ne correspond au selector, le Service existe toujours mais ne dispose d'aucune destination vers laquelle transmettre les requêtes.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
 Les trois réplicas sont répartis sur les trois nœuds du cluster : le master et les deux workers.

   ```
   NAME                   READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
   site-66dd56fff-6f7nt    1/1     Running   0          45s   10.42.1.6   k3d-lab-agent-1    <none>           <none>
   site-66dd56fff-99q9d    1/1     Running   0          6s    10.42.0.6   k3d-lab-agent-0    <none>           <none>
   site-66dd56fff-dl2lv    1/1     Running   0          6s    10.42.2.8   k3d-lab-server-0   <none>           <none>
   ```
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >Le pod est passé en statut ErrImagePull puis ImagePullBackOff car Kubernetes ne parvenait pas à télécharger l'image nginx:9.99. La commande kubectl describe pod -l app=site a permis d'identifier le problème.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >Oui, le site restait accessible. Les trois anciens pods utilisant Nginx 1.28 continuaient de fonctionner. Kubernetes ne les supprimait pas car le nouveau podn'était pas disponible. Le Service continuait donc de transmettre le trafic aux pods opérationnels.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://obscure-giggle-4jj7p5q4pwx9hqr44-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui, Portainer et kubectl communiquent tous les deux avec l'API Server de Kubernetes. Le Deployment mario créé depuis Portainer est visible avec la commande kubectl get deploy mario. Il possède un réplica opérationnel (1/1).

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > Bonus A : configuration d'un Ingress Traefik permettant d'accéder au site sur le port 8081 sans port-forward.
    > Bonus B : ajout d'une readinessProbe HTTP et de limites de ressources CPU et mémoire.

---

**Score obtenu avec `./scripts/check.sh` :** 18/18
