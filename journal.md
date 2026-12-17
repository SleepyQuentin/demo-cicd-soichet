## TP 07
| Run     | Heure | Durée | Lien du run |
| ------- | ----- | ----- | ----------- |
| prévu   | 8h47  |  30s  | —           |
| 1er run | 8h50  |  27s  |https://github.com/SleepyQuentin/demo-cicd-soichet/actions/runs/50004234169/attempts/1             |
| 2e run  | 8h56  |  18s  |  https://github.com/SleepyQuentin/demo-cicd-soichet/actions/runs/50004234169/attempts/2           |


Attempt 1 :

maven cache is not found

Attempt 2: 

Cache restored successfully
Cache restored from key: setup-java-Linux-x64-maven-d487742443d557c93d7fb93a80484cbf4450c57ce808688bc68ea41629cddc6f


au 1er run le cache Maven est vide donc Maven télécharge toutes les dépendances depuis Maven Central (et les met en cache en fin de job), tandis qu'au 2ᵉ run le cache est restauré directement ce qui évite les téléchargements.

si on mets uniquement 25 dans la matrice le build 21 va dire qu'il ne supporte pas la version 25

