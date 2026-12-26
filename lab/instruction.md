# Laboratoire Docker

Depuis Ubuntu, ouvrir un terminal dans le répertoire laboratoire de cette archive, qui contient déjà Dockerfile et index.html. Utiliser une VM dédiée. Si les trois conteneurs du TP existent déjà, reprendre à la vérification avec docker ps, sans les recréer. Ne pas supprimer de conteneur inconnu.

## 15.6   TP • Construire une image web

## Étape 1   Préparer une seule VM Ubuntu

Prévoir Ubuntu Server 24.04 LTS, 2 vCPU, 3 Go de RAM, une connexion Internet et un compte sudo. Exécuter les commandes dans Bash sur Ubuntu. Sur une VM neuve sans Docker, installer les paquets de la distribution avec les deux premières lignes.

~~~bash
sudo apt update && sudo apt install -y docker.io curl
sudo systemctl enable --now docker
sudo docker version
sudo docker info | grep -Ei 'storage driver|cgroup'
sudo docker run --rm hello-world
~~~

Vérifier que le client et le serveur répondent. Relever le pilote de stockage et la version des cgroups. Les lectures de fichiers de la page 8 supposent cgroups v2.

## 15.6.1   Préparer les fichiers

Vérifier les fichiers fournis avec `cat Dockerfile index.html`.

## 15.6.2   Construire et vérifier

~~~bash
sudo docker build -t innia-web:v1 .
sudo docker image ls innia-web
~~~

Le point final désigne le dossier courant. Relever l’étiquette et l’identifiant de l’image.

## 15.7   TP • Exécuter et observer les serveurs

## Étape 2   Créer trois instances identiques

Vérifier avec sudo docker ps -a que les noms web1 à web3 sont libres. La boucle publie les ports 8081 à 8083 uniquement sur l’interface locale de la VM.

~~~bash
for i in 1 2 3; do
  sudo docker run -d --name web$i -p 127.0.0.1:808$i:80 innia-web:v1
done
sudo docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Ports}}'
for i in 1 2 3; do curl -fsS http://127.0.0.1:808$i/; done
~~~

## 15.7.1   Comparer les identifiants

Identifier le processus principal sur Ubuntu, puis examiner sa visibilité dans web1. La variable pid reste disponible dans le terminal courant.

~~~bash
sudo docker top web1
pid=$(sudo docker inspect -f '{{.State.Pid}}' web1)
ps -p "$pid" -o pid,ppid,comm
sudo grep '^NSpid:' /proc/"$pid"/status
sudo docker exec web1 ps
~~~

## 15.7.2   Lire la sortie

Sur la ligne NSpid, comparer le premier identifiant avec celui fourni par inspect et le dernier avec celui du processus principal vu dans web1. Repérer le processus maître de Nginx plutôt qu’un processus de travail. La commande ps elle-même peut apparaître dans la liste.

Si un serveur ne répond pas, examiner sudo docker logs web1 en adaptant le nom. Vérifier le port publié et l’état du conteneur avant de poursuivre.

## 15.8   TP • Tester les fichiers et les ressources

## 15.8.1   Modifier une seule page

~~~bash
sudo docker history innia-web:v1
sudo docker image inspect -f '{{json .RootFS.Layers}}' innia-web:v1
f=/usr/share/nginx/html/index.html
sudo docker exec web1 sh -c "echo 'Page de web1' > $f"
for i in 1 2 3; do echo web$i; curl -fsS 127.0.0.1:808$i; done
sudo docker diff web1 | grep index.html
~~~

## 15.8.2   Comparer deux charges identiques

Observer sudo docker stats web3 dans un second terminal. Relever le CPU au repos puis sous charge à 5, 10 et 15 secondes.

~~~bash
sudo docker exec web3 timeout 20 sh -c 'while :; do :; done'
~~~

Appliquer les limites, lire les compteurs, répéter la charge puis relire cpu.stat.

~~~bash
sudo docker update --cpus=0.5 --memory=128m --memory-swap=128m web3
sudo docker exec web3 cat /sys/fs/cgroup/cpu.max
sudo docker exec web3 cat /sys/fs/cgroup/memory.max
sudo docker exec web3 cat /sys/fs/cgroup/cpu.stat
~~~

## 15.8.3   Comparer redémarrage et recréation

Supprimer uniquement le web1 jetable du TP. Sa couche modifiable sera perdue.

~~~bash
sudo docker restart web1
curl -fsS 127.0.0.1:8081
sudo docker stop web1 && sudo docker rm web1
sudo docker run -d --name web1 -p 127.0.0.1:8081:80 innia-web:v1
curl -fsS 127.0.0.1:8081
~~~

## Exploitation

Pour chaque ligne de mesures.csv, calculer la moyenne des trois lectures CPU et relever la mémoire utilisée à 15 secondes en Mio. Avant et après chaque essai, lire nr_throttled dans cpu.stat. Une limite de 128 Mio ne signifie pas que le serveur consomme 128 Mio. Le test de calcul se termine automatiquement après 20 secondes. Une sortie non nulle de timeout est attendue.

Si curl échoue, attendre le démarrage de Nginx et contrôler `sudo docker logs web1`. En cas de conflit de port, vérifier les publications avec `sudo docker ps`. Pour arrêter uniquement les trois instances créées pour cet exercice, utiliser `sudo docker stop web1 web2 web3`.
