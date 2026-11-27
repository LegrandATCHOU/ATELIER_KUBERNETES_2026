# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** Legrand ATCHOU (compte GitHub : LegrandATCHOU)
**Groupe :** SOLO

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > **3 nœuds**, tous `Ready` : `k3d-lab-server-0` (rôle `control-plane`, le « master » : il héberge l'API Server, le scheduler, le controller-manager et etcd — il pilote le cluster), et `k3d-lab-agent-0` + `k3d-lab-agent-1` (rôle `<none>`, les deux **workers** : ce sont eux qui exécutent les pods).
   >
   > Sortie réelle :
   > ```
   > NAME               STATUS   ROLES           AGE   VERSION        INTERNAL-IP
   > k3d-lab-agent-0    Ready    <none>          16m   v1.35.5+k3s1   172.18.0.4
   > k3d-lab-agent-1    Ready    <none>          16m   v1.35.5+k3s1   172.18.0.3
   > k3d-lab-server-0   Ready    control-plane   16m   v1.35.5+k3s1   172.18.0.2
   > ```
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > `docker ps` montre **4 conteneurs** : `k3d-lab-server-0`, `k3d-lab-agent-0`, `k3d-lab-agent-1` (image `rancher/k3s:v1.35.5-k3s1` — chaque nœud est un conteneur qui fait tourner **k3s**, la distribution Kubernetes légère) et `k3d-lab-serverlb` (image `k3d-proxy` : le **load balancer** qui répartit le trafic entrant vers les nœuds). Concrètement, un « nœud » k3d est donc simplement un **conteneur Docker exécutant k3s** ; les relations entre kubectl/docker ps sont : 1 nœud Kubernetes = 1 conteneur Docker.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Un **Deployment** `web`, qui a créé automatiquement un **ReplicaSet** `web-68d995574f`, qui a lui-même créé un **Pod** `web-68d995574f-2v2p8`. Puis `kubectl expose` a créé un **Service** `web` (type ClusterIP, port 80). (`kubectl get all` montre aussi le Service par défaut `kubernetes`.)
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Le pod est passé en `Terminating`, et **quasi instantanément un nouveau pod du même ReplicaSet est apparu** (statut `Pending` → `ContainerCreating` → `Running`) avec un **autre nom** (`web-68d995574f-c9hz5`). Pourquoi : on ne déploie pas un pod isolé mais un **Deployment**, dont le ReplicaSet maintient le nombre désiré de réplicas (1 ici). Dès qu'un pod disparaît, le contrôleur constate l'écart entre l'**état désiré** et l'**état réel** et recrée un pod : c'est la **boucle de réconciliation**.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > **Non.** Après suppression du pod et relance du tunnel, la page redevenait `Welcome to nginx!` (page d'origine). Pourquoi : le système de fichiers d'un conteneur est **éphémère** — la modification faite par `kubectl exec` (`echo ... > /usr/share/nginx/html/index.html`) vivait dans la couche inscriptible du conteneur détruit ; le nouveau pod repart de l'**image** d'origine.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Un `port-forward` vers un Service s'attache en réalité à **un seul pod**. Quand ce pod meurt, le tunnel perd sa cible et se coupe. La cause était visible dans `/tmp/web.log` :
   > ```
   > E1127 error forwarding port 8080 -> 80: error forwarding port 80 to pod
   > 6fce0e64...: network namespace for sandbox "6fce0e64..." is closed
   > error: lost connection to pod
   > ```

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `create` est **impératif** : on décrit quoi faire sur la ligne de commande, une seule fois (il échoue si l'objet existe déjà), et rien n'est tracé dans un fichier. `apply` est **déclaratif** : on décrit l'**état désiré** dans des manifestes YAML versionnés dans Git ; `apply` crée l'objet s'il n'existe pas, sinon le **met à jour** pour le rapprocher de l'état décrit. C'est idempotent, rejouable, diffusable en équipe et auditable (`kubectl diff`) — le principe GitOps.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le `selector` (ici `app: site`) indique quels pods reçoivent le trafic : le Service sélectionne en permanence les pods dont les **labels** correspondent et les ajoute à ses **endpoints**. S'il ne correspond à aucun pod, le Service est créé mais n'a **aucun endpoint** : le trafic n'a nulle part où aller — `kubectl get endpoints site` est vide et les requêtes échouent (connexion refusée / 503 via l'Ingress). Le manifeste s'applique quand même : c'est au moment de la requête que ça casse.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                    READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
   site-d76549ddf-8cjd7    1/1     Running   0          3m    10.42.1.13  k3d-lab-agent-1    <none>           <none>
   site-d76549ddf-lk6b6    1/1     Running   0          3m    10.42.3.9   k3d-lab-agent-0    <none>           <none>
   site-d76549ddf-zszml    1/1     Running   0          3m    10.42.0.10  k3d-lab-server-0   <none>           <none>
   ```
   > Kubernetes a réparti les 3 pods sur les **3 nœuds** (les 2 workers **et** le control-plane — k3s autorise par défaut la planification sur le master ; sur un cluster « production » il serait normalement cordonné).
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Statut **`ImagePullBackOff`**. La cause exacte vient de `kubectl describe pod -l app=site` (section **Events**) :
    > ```
    > Normal   BackOff    kubelet   Back-off pulling image "nginx:9.99"
    > Warning  Failed     kubelet   Error: ImagePullBackOff
    > Warning  Failed     kubelet   Failed to pull image "nginx:9.99": ... NotFound ...
    > failed to resolve reference "docker.io/library/nginx:9.99":
    > docker.io/library/nginx:9.99: not found
    > ```
    > → le tag `9.99` **n'existe pas** sur Docker Hub. (`kubectl get pods` donne le statut, `describe` donne la cause.)
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > **Oui.** `curl` sur le port-forward a continué de renvoyer la page (test refait avec un tunnel frais : HTTP 200 avec le `<h1>` pendant que le pod `nginx:9.99` était en `ImagePullBackOff`). Pourquoi : le rolling update remplace les pods **progressivement** (`maxUnavailable`/`maxSurge` par défaut 25 %) — les 3 pods `nginx:1.28` sains continuaient de tourner et le Service continuait de les servir ; le pod cassé n'étant jamais « Ready », il n'a jamais reçu de trafic. Le `kubectl rollout undo deploy/site` est ensuite revenu proprement à la révision précédente, et `kubectl diff -f k8s/site/` confirmait que cluster et fichiers Git étaient réalignés.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > Mario tourne (Deployment `mario` 1/1 Running, page « **Super Mario Bros in HTML5** » servie sur le port 85 via `kubectl port-forward svc/mario 8585:85`).
    > **URL publique de démonstration** (tunnel Cloudflare vers le pod, testée en navigation privée : HTTP 200) :
    > `https://hindu-engaging-nirvana-mouse.trycloudflare.com`
    > **Note sur l'environnement** : mon Codespace était indisponible (budget d'utilisation gratuite dépassé), l'atelier a donc été réalisé dans un environnement Linux équivalent (Docker + k3d, mêmes commandes que le README). Cette URL est produite par un tunnel temporaire (`cloudflared tunnel --url http://localhost:8585`) et reste valable tant que ma session est ouverte ; l'URL permanente `https://<nom-du-codespace>-8585.app.github.dev/` se génèrera via l'onglet PORTS du Codespace dès que mon quota est rétabli, et je peux refaire la manipulation en démonstration.
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui : `kubectl get deploy mario` retrouve bien le Deployment créé via Portainer (1/1 READY). **Portainer et kubectl parlent au même composant : l'API Server du control-plane.** Portainer n'est qu'un « pilote » graphique qui passe des appels à la même API Kubernetes (on le voit : Portainer liste exactement les mêmes objets que kubectl — deployments `mario`, `site`, `web`, ConfigMap `site-html`). Une ressource créée par Portainer est donc parfaitement visible et manipulable en ligne de commande, et réciproquement. (Différence cosmétique possible : Portainer ajoute ses propres labels/annotations lors d'un déploiement via son éditeur, mais l'objet final est le même.)

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > **A — Ingress** : `ingress.yaml` complété (`service: site`, `port: 80`), classe Traefik (embarquée dans k3s). Le site répond sur le port 8081 du load balancer (HTTP 200 avec le `<h1>`). Test de résilience : après suppression des pods, le site reste accessible (HTTP 200 mesuré pendant la recréation — au pire un bref 503 le temps que le ReplicaSet recrée un pod, retour automatique à 200). C'est plus robuste que les `port-forward`, qui sont attachés à un pod unique et meurent avec lui.
    > Démo publique du site (tunnel temporaire, valable pendant la session) : `https://protecting-retreat-agent-exam.trycloudflare.com`
    >
    > **B — Probes et ressources** : ajout d'une `readinessProbe` HTTP sur `/` (port 80) et de `resources` (requests 50m CPU / 32Mi, limits 100m CPU / 64Mi). Test avec `path: /nope` : le pod reste **`READY 0/1`** (jamais Ready), le rollout **bloque**, le pod est exclu des endpoints — mais le site reste accessible car ce sont les anciens pods sains qui servent le trafic. Une sonde sur un mauvais chemin « met le pod au placard » sans le tuer.
    >
    > **C — Maintenance d'un nœud** : `kubectl drain k3d-lab-agent-0 --ignore-daemonsets --delete-emptydir-data` → les pods du nœud sont **évincés** (site, mario, web) et recréés **sur les autres nœuds** par leurs ReplicaSets ; le nœud passe en `Ready,SchedulingDisabled`. Après `uncordon`, les pods **ne reviennent pas tout seuls** : le scheduler ne replanifie que les *nouveaux* pods — les pods en cours ne se déplacent jamais d'eux-mêmes.
    >
    > **D — Namespaces** : `kubectl create namespace prod` puis `kubectl apply -n prod -f k8s/site/` → une seconde copie complète du site (3 réplicas Running) vit dans `prod`, isolée de celle de `default` (Deployment/Service/ConfigMap distincts, visibles séparément dans Portainer).

---

**Score obtenu avec `./scripts/check.sh` : 18 / 18** (l'exercice 3 n'est pas vérifiable automatiquement)
