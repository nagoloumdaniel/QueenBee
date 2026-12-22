# Annexe A3 - Hypothèses et calcul du retour sur investissement

> **Ce que cette annexe démontre** : la faisabilité économique de QueenBee est chiffrée avec une hypothèse basse et une hypothèse haute, et ses limites sont connues.
> Renvoi : Bloc 1, partie 2 (C1.1, critère Ce1.1.3). Ticket KAN-35 (T009). Calcul du 2026-12-22, version 1.
> Calcul complet et modifiable : [A3-roi.xlsx](A3-roi.xlsx) (onglets `Calcul` et `Hypotheses`).

## Question posée
Les visites de terrain évitées grâce à QueenBee compensent-elles les heures de travail nécessaires pour construire la plateforme ?

## Méthode
1. **Gain par an** = visites évitées x coût d'une visite.
2. **Coût d'une visite** = temps passé (trajet compris) + essence.
3. **Coût du projet** = heures de l'équipe x prix d'une heure.
4. **Délai de remboursement** = coût du projet / gain par an.

## Hypothèses
Le cahier des charges ne donne ni le nombre de visites, ni leur durée, ni leur coût. Les lignes « supposition » sont donc à confirmer auprès de BeeAfrica.

| Donnée | Basse | Haute | Origine |
|---|---|---|---|
| Apiculteurs actifs | 300 | 300 | Cahier des charges, 1.4 |
| Visites par an | 8 000 | 9 300 | Déduit des trois profils du simulateur (cahier des charges) : 30 % chaque semaine, 50 % toutes les 2 à 3 semaines, 20 % chaque mois. Profils simulés, non mesurés |
| Visites évitées | 10 % | 25 % | 25 % : objectif du cahier des charges, 1.3. 10 % : supposition |
| Durée d'une visite, trajet compris | 2 h | 4 h | Supposition |
| Valeur d'une heure | 237 FCFA | 433 FCFA | Salaire minimum agricole au Sénégal ; salaire minimum général en Côte d'Ivoire [1] |
| Trajet aller-retour à moto (2,5 L aux 100 km) | 10 km | 30 km | Supposition |
| Essence | 912 FCFA/L | 912 FCFA/L | Moyenne du Sénégal (990) [2], de la Côte d'Ivoire (905) [2] et du Cameroun (840) [3] |
| Heures de l'équipe | 596 h | 596 h | Somme des « Heures max » de `docs/jira/backlog-spec.md` (prévu, pas réalisé) |
| Prix d'une heure de l'équipe | 4,50 € | 4,50 € | Gratification minimale d'un stagiaire en France [4] |

Conversion : 1 € = 655,957 FCFA (parité fixe).

## Résultats

| | Basse | Haute |
|---|---|---|
| Visites évitées par an | 800 | 2 325 |
| Coût d'une visite | 1,07 € | 3,68 € |
| **Gain par an** | **856 €** | **8 562 €** |
| Coût du projet | 2 682 € | 2 682 € |
| **Délai de remboursement** | **3,1 ans** | **0,3 an (environ 4 mois)** |
| ROI sur 3 ans | -4 % | +858 % |

- Dans l'hypothèse basse, le projet n'est **pas tout à fait remboursé en 3 ans** : il manque 115 €.
- Avec le même coût de visite (1,07 €), il faut éviter environ **836 visites par an, soit 10,4 %**, pour être remboursé en 3 ans.
- L'écart entre les deux résultats est d'un facteur 10. Il vient surtout du coût d'une visite et du taux de visites évitées : ce sont les deux données à mesurer en premier.

## Test de sensibilité : équipe payée au prix du marché
Avec un développeur à 25 € de l'heure (supposition), le projet coûte 14 900 €. Le délai passe à **17,4 ans** dans l'hypothèse basse et à **1,7 an** dans l'hypothèse haute. La rentabilité dépend donc fortement du cadre pédagogique du projet.

## Limites
- Les capteurs, les passerelles et l'hébergement ne sont **pas comptés** : le délai réel sera plus long.
- Les colonies sauvées et le miel gagné grâce aux alertes ne sont pas comptés non plus : le gain réel peut être plus grand.
- Le gain est surtout du **temps libéré pour les apiculteurs**, et non de l'argent versé à BeeAfrica.
- Les heures sont celles du projet entier et non de la seule automatisation, car les visites sont évitées grâce à toute la plateforme (capteurs, alertes, application).
- Les données de terrain n'ont pas été vérifiées.

## Conclusion
La faisabilité économique est **conditionnelle**. Je recommande de poursuivre avec un site pilote, de mesurer pendant ce pilote la durée des visites, la distance et la part de visites évitées, puis de refaire ce calcul avec le prix du matériel avant de généraliser.

## Sources
Consultées le 2026-12-22.
1. Socium, « Minimum wage Africa: 2026 SMIG table by country » : <https://socium.link/en/ressources/articles/smig-afrique>
2. Senego, 26/08/2026 : <https://senego.com/carburant-luemoa-face-a-des-ecarts-de-prix-du-simple-au-double_1997144.html>
3. Investir au Cameroun, prix à Douala en décembre 2026 : <https://www.investiraucameroun.com/energie/0212-24226-carburants-la-baisse-des-couts-d-importation-reduit-de-75-le-soutien-public-au-litre-de-super-en-decembre-2026>
4. Service-Public Entreprendre, gratification minimale d'un stagiaire : <https://entreprendre.service-public.gouv.fr/vosdroits/F32131>
