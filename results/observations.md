# Observations du groupe 15

## Construction et déploiement

La capture 01 indique un avertissement sur le constructeur historique. La capture 02 confirme la réussite de la construction. L’image innia-web:v1 a pour identifiant court a6a29c65955a. Docker affiche 102 MB sur disque et 28.8 MB dans la colonne CONTENT SIZE. Ces valeurs ne décrivent pas la RAM.

| Serveur | Identifiant court | Port Ubuntu | Port Nginx | Réponse après modification |
|---|---|---|---|---|
| web1 | 6784be6abe86 | 8081 | 80 | Page de web1 |
| web2 | 120e3054535b | 8082 | 80 | INNIA - Version originale |
| web3 | 404de88b768d | 8083 | 80 | INNIA - Version originale |

La capture 03 montre trois conteneurs actifs et la capture 07 fournit la commande utilisée. Les identifiants changent à chaque recréation.

## Processus

Les captures 04 et 05 montrent le processus maître Nginx sous le PID 18060 sur Ubuntu et le PID 1 dans web1. Les deux processus de travail portent les PID 18147 et 18148 sur Ubuntu, et 30 et 31 dans le conteneur. Le PID 32 correspond à la commande ps elle-même. La ligne NSpid permet de confirmer directement la correspondance lors du prochain essai.

## Stockage

La capture 06 montre que seul web1 renvoie le texte modifié. Cette observation est compatible avec une couche modifiable propre à chaque instance. Elle ne suffit pas à identifier le pilote de stockage.

## Essais restant à documenter

- Pilote de stockage et nombre de couches de fichiers : à relever.
- Réponse de web1 après redémarrage puis recréation : à relever.
- CPU, RAM et compteurs de limitation : remplir mesures.csv. Une cellule vide indique une donnée absente, jamais une consommation nulle.
