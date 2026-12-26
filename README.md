# Projet 15 — Docker et les systèmes d’exploitation

INNIA • Groupe 15 • Conteneurisation et orchestration

Trois instances de Nginx partagent une image. La première sert à tester les écritures, la deuxième sert de témoin et la troisième permet de mesurer un quota CPU.

## Parcours

1. Lire le [rapport PDF](documentation/Rapport_Chapitre_15.pdf) ou ouvrir le [chapitre Word](documentation/Rapport_Chapitre_15.docx).
2. Suivre les [manipulations](laboratoire/instructions.md) dans Ubuntu. Les sources fournies reproduisent la page visible dans les captures.
3. Comparer les résultats aux [observations](resultats/observations.md). Compléter [mesures.csv](resultats/mesures.csv) puis reporter les mesures en page 9.
4. Consulter la [bibliographie](references/bibliographie.md).

## Captures originales converties en PNG

| Fichier dans captures/ | Contenu |
|---|---|
| [01](captures/01_debut_construction.png) | Début de la construction et avertissement du constructeur |
| [02](captures/02_construction.png) | Image construite et identifiant |
| [03](captures/03_conteneurs.png) | Trois serveurs et leurs ports |
| [04](captures/04_processus_hote.png) | Processus vus par Ubuntu |
| [05](captures/05_processus_conteneur.png) | Processus vus par web1 |
| [06](captures/06_isolation.png) | Comparaison HTTP après modification |
| [07](captures/07_lancement.png) | Boucle de lancement |

Les noms décrivent les preuves disponibles. Les versions de la VM, les couches et la consommation ne figurent pas dans les captures. Les commandes de collecte sont dans le guide. Les invites de terminal affichent le nom du compte et de la machine. Vérifier ces informations avant une publication publique.


