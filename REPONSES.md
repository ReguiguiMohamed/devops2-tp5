# TP5 — Réponses

**Nom Prénom :** Mohamed Reguigui

> Répondez sous chaque question. Si vous avez utilisé `scripts/rattrapage.sh`, indiquez ici pour quelle(s) partie(s) :

## Partie 1 — Intégration continue

**Q1.** Mettez en correspondance le job Jenkins `site-cours-ci` de la séance 6 et `ci.yml` : qu'est-ce qui remplace *Provide Node & npm*, l'étape shell, la publication JUnit ? Qui fournit la machine qui exécute le job ?

`actions/setup-node` installe Node et npm, et les étapes `run` exécutent les commandes shell. Les résultats restent dans les logs, sans rapport JUnit. GitHub fournit le runner Ubuntu.

**Q2.** À quoi sert `cache: npm` ? Pourquoi `npm ci` et pas `npm install` en intégration continue ?

Le cache évite de retélécharger les paquets. `npm ci` repart de zéro, suit le lockfile et échoue s’il ne correspond pas à `package.json`.

**Q3.** Le run rouge est apparu *après* le push. Que faudrait-il configurer sur GitHub pour qu'un code rouge ne puisse jamais arriver sur `main` ?

Protéger `main` en imposant une pull request et la réussite du check `tests`, sans dérogation.

## Partie 2 — Kubernetes

**Q4.** Deployment ou Service : lequel crée les pods, lequel leur donne une adresse ? Pourquoi le front joint-il `http://strapi:1337` et pas l'IP d'un pod ?

Le Deployment crée les pods. Le Service donne au front une adresse stable (`strapi:1337`), même si les IP des pods changent.

**Q5.** Qu'avez-vous observé au démarrage de Strapi, sans `depends_on` ? Pourquoi cela finit-il par fonctionner ? À quoi sert la `readinessProbe` ?

Strapi peut redémarrer plusieurs fois pendant que PostgreSQL démarre. La `readinessProbe` laisse passer le trafic dès que `/_health` répond correctement.

**Q6.** Après `kubectl delete pod` sur un pod du front, puis sur `postgres-0`, que s'est-il passé ? Pourquoi les cours ont-ils survécu ?

Kubernetes recrée les deux pods. PostgreSQL retrouve les cours sur son volume persistant.

**Q7.** Le Secret est-il chiffré (`kubectl -n cours get secret cours-secrets -o yaml`) ? Quel est le risque d'un Secret commité dans un dépôt public ? Citez une solution.

Dans le YAML, le Base64 se décode facilement. Si le dépôt est public, n’importe qui peut lire les identifiants. Une solution est de chiffrer le Secret avec Sealed Secrets avant de le commiter.

## Partie 3 — GitOps

**Q8.** Push ou pull : qui applique les manifests sur le cluster ? Pourquoi la CI n'a-t-elle besoin d'aucun accès au cluster, ni votre poste d'aucune connexion entrante ?

**Q9.** Après `kubectl scale … --replicas=3`, que s'est-il passé ? Dans quel cas `selfHeal` est-il précieux, dans quel cas est-il gênant ?

**Q10.** Pourquoi a-t-on réglé l'intervalle de lecture de Git à 30 s ? Comment Argo CD serait-il prévenu d'un commit en entreprise ?

## Partie 4 — Release de bout en bout

**Q11.** Après le push du nouveau titre sans tag, pourquoi le site n'a-t-il pas changé ? Distinguez intégration continue, livraison continue et déploiement continu.

**Q12.** Décrivez la chaîne qui va du tag `v0.3.0` aux nouveaux pods en citant chaque job et qui fait quoi. Pourquoi le commit du bot ne relance-t-il aucun workflow ?

**Q13.** `v0.3.1` : quel job a échoué, lesquels ont été ignorés ? Pourquoi le cluster n'a-t-il pas bougé ?

**Q14.** Rollback par `git revert` ou par le bouton *Rollback* d'Argo CD : pourquoi Git ? Que montre `git log --oneline k8s/kustomization.yaml` ?

**Q15.** Pourquoi `ImagePullBackOff` quand le package est privé ? Comment déployer depuis un registre privé ?

## Partie 5 — Synthèse

**Q16.** Comparez la séance 6 et ce TP (Jenkins / GitHub Actions, Ansible / Argo CD, Compose / Kubernetes, Nexus / GHCR) : un avantage de chaque côté. Kustomize ou Helm : lequel pour votre application, lequel pour installer Argo CD, et pourquoi ?

**Q17.** Les tests E2E Playwright ne font pas partie de la chaîne. Où les placeriez-vous dans une chaîne GitOps ?
