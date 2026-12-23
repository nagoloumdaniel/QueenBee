# Périmètre front-end et compétence C2.3

> Ticket KAN-83 (T012). Statut : **proposition du groupe, à valider par Land Hack et Ibrahima Gueye dans la PR**.
> Aucun tuteur n'est attribué au groupe à ce jour : **aucun accord de tuteur n'a été obtenu**.
> Auteur : Wissam Ait El Hadii. Relecteur : Land Hack. Version du 2026-12-22.

## Pourquoi cette note

QueenBee est notre projet fil rouge de Mastère 1, réalisé à trois. C'est une plateforme qui suit des ruches connectées pour l'association BeeAfrica : 3 pays, 8 sites, environ 400 ruches. Des capteurs mesurent l'état des ruches, et les apiculteurs notent leurs visites sur le terrain, souvent sans réseau.

Le Bloc 2 demande de prouver la compétence **C2.3 - Piloter le développement front-end**. Or la spécialité Développement de QueenBee est orientée DevOps. Le modèle du dossier autorise donc deux supports, l'application terrain hors ligne ou le tableau de bord de l'administrateur, **après accord du tuteur**.

Le groupe n'a pas de tuteur. Cette note fixe donc le périmètre par une décision du groupe. Cette décision ne remplace pas l'accord demandé par le modèle : ce point reste un risque ouvert, décrit plus bas.

## Ce qui est livré en front-end

| Livrable | Pour qui | Contenu | Période prévue |
| --- | --- | --- | --- |
| Application mobile **Flutter**, utilisable sans réseau (`apps/mobile`) | Apiculteurs | Mes ruches, détail d'une ruche, inspection avec photo, alertes, récolte, synchronisation | février à mai 2027 |
| Dashboard web **Next.js**, un espace par rôle (`apps/web`) | Coordinateur, gestionnaire, administrateur | Ruches à risque et visites, indicateurs et comparaison des sites, comptes, seuils et suivi technique | février à mai 2027 |

Dates du planning : du 9 février au 3 mai 2027. À ce jour, le dépôt contient seulement le squelette des deux applications : les écrans restent à développer.

## Ce qui est livré ailleurs (hors C2.3)

- **Back-end** : API FastAPI, authentification et droits, base PostgreSQL.
- **Edge** (sur le site des ruches) : passerelle, cache local et envoi des mesures après une coupure.
- **Data** : ingestion des mesures, règles d'alerte, simulateur de capteurs.
- **Exploitation** : CI/CD, conteneurs, déploiement, supervision.

Le front-end n'accède jamais directement à la base : il passe par l'API.

## Lien avec les critères de C2.3

| Critère | Preuve prévue |
| --- | --- |
| Ce2.3.1 Choix fondés sur la veille | Document de choix techniques `docs/adr/0001-stack.md` (Flutter et Next.js comparés à d'autres solutions) |
| Ce2.3.2 Contributions des métiers du design, responsive | Maquettes Figma, test des maquettes par 5 personnes et corrections |
| Ce2.3.3 HTML5, CSS3, JavaScript | Dashboard web surtout, car Flutter utilise le langage Dart |
| Ce2.3.4 Bibliothèques et frameworks | Next.js (React) et Flutter, extraits de code d'un composant |
| Ce2.3.5 Navigation fluide et accessible | Audits d'accessibilité web (axe) et mobile (TalkBack), prévus en mai 2027 |

Les deux livrables se complètent : le mobile montre l'usage sans réseau, le web couvre les langages cités par le référentiel.

## Répartition

Le front-end est partagé entre les trois membres. Chacun présente dans son dossier les écrans qu'il a réalisés. Pour Wissam, le backlog prévoit notamment la connexion, la carte des ruches, le début de l'inspection, la synchronisation et la récolte (mobile), ainsi que la liste des ruches à risque, la validation des récoltes et la gestion des utilisateurs (web).

## Décision proposée

1. L'application mobile et le dashboard web (trois espaces : coordinateur, gestionnaire, administrateur) servent de preuve pour C2.3 dans les trois dossiers individuels.
2. Un audit d'accessibilité et des mesures d'éco-conception sont joints comme preuves.
3. En soutenance, une démonstration en direct de quelques minutes est prévue, avec une vidéo de secours.

La décision est prise quand Land Hack et Ibrahima Gueye l'ont validée par écrit dans la PR.

## Risque ouvert : pas d'accord de tuteur

- **Risque** : le jury peut contester l'usage de QueenBee pour C2.3, car le modèle du Bloc 2 demande un accord. C'est lié au risque R4 du registre des risques.
- **Action** : si l'école désigne un tuteur ou un responsable de formation, lui soumettre cette note et garder sa réponse écrite. Trois questions à poser : le volume suffit-il, ces preuves conviennent-elles, ce format de démonstration convient-il ?
- **Recours** : le modèle prévoit une interface réalisée en entreprise, avec captures anonymisées.
