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

si on mets 25 dans la version de maven le build 21 va dire qu'il ne supporte pas la version 25

[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.15.0:compile (default-compile) on project demo-cicd: Fatal error compiling: error: release version 25 not supported -> [Help 1]

we do have an error in the maven verify that do not support version 25.

 curl.exe -s http://localhost:8081/version
{"version":"0.1.0-SNAPSHOT"}

### Étape 10 — Upload sans `if-no-files-found: error`

- Prédiction : sans `if-no-files-found: error` et avec un chemin inexistant, le job passera quand même au **vert** (warning par défaut) et le run ne contiendra **aucun artifact**.
- Constat (run [50014213041](https://github.com/SleepyQuentin/demo-cicd-soichet/actions/runs/50014213041)) : prédiction confirmée — le job est vert avec 0 artifact, et l'étape d'upload affiche :
  `Warning: No files were found with the provided path: target/inexistant/*.jar. No artifacts will be uploaded.`

## TP 08

### Étape 7 — Seuil JaCoCo (80 % sur `Version`)

- Prédiction : le build va échouer, en pensant que `nextMinor()` n'est pas utilisée.
- Écart : le build échoue bien (75 % < 80 %), mais `nextMinor()` est à 100 % — la méthode jamais appelée est `nextPatch()` (0 %), avec aussi des branches non couvertes dans le constructeur (négatifs), `parse` (`NumberFormatException`) et `compareTo` (`patch`).

```
[WARNING] Rule violated for class org.sebsy.cicd.Version: instructions covered ratio is 0.75, but expected minimum is 0.80
```

### Étape 12 — Diagnostic SpotBugs

```
[ERROR] Low: Comparison of String objects using == or != in org.sebsy.cicd.App.health(HttpExchange) [org.sebsy.cicd.App] At App.java:[line 38] ES_COMPARING_STRINGS_WITH_EQ
```

- Run rouge : https://github.com/SleepyQuentin/demo-cicd-soichet/actions/runs/50056063084/job/154314468479?pr=4
- Diagnostic : en Java, `==` compare les références mémoire de deux `String` au lieu de leur contenu, qu'il faut comparer avec `.equals()` / `.equalsIgnoreCase()`.

### Étape 18 — Blocage par le ruleset (hors compte)

- PR #7 (`test/coverage-blocked`, run https://github.com/SleepyQuentin/demo-cicd-soichet/actions/runs/50098294312) :
```
[WARNING] Rule violated for class org.sebsy.cicd.Version: instructions covered ratio is 0.75, but expected minimum is 0.80
[ERROR] Failed to execute goal org.jacoco:jacoco-maven-plugin:0.8.15:check (check) on project demo-cicd: Coverage checks have not been met. See log for details. -> [Help 1]
```
- Zone de fusion de la PR :
```
All checks have failed — 2 failing checks
  CI / build (21) (pull_request) Required
  CI / build (25) (pull_request) Required
Merging is blocked — Merging can be performed automatically once the requested changes are addressed.
```

