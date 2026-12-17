#Note de synthèse — Prédiction du churn

**La campagne de rétention:** Le taux de résiliation est légèrement plus élevé dans le groupe qui reçoit la campagne (17,9 %) que dans le groupe témoin (16,3 %). Mais les clients du groupe traité sont beaucoup plus jeunes (39,5 mois d'ancienneté contre 68,2). Les deux groupes ne sont donc pas comparables. Conclusion : il ne faut pas arrêter la campagne sur cette seule base. Il faudrait un groupe témoin vraiment comparable pour trancher.

**Les principaux facteurs de churn:** Deux facteurs ressortent. D'abord, le temps d'attente au support : les clients qui résilient attendent en moyenne 24 minutes contre 15 minutes pour ceux qui restent. Ensuite, l'absence de note : quand un client n'a pas noté le service, il résilie beaucoup plus souvent (36 % contre 14 %). J'ai donc gardé cette information dans le modèle.

**Les performances du modèle:** J'ai utilisé un modèle simple (régression logistique, score 0,783) puis un modèle plus avancé (HistGradientBoosting, score 0,793). Le modèle avancé améliore légèrement la prédiction. Le modèle génère 6 000 probabilités de résiliation pour les clients du fichier test, enregistrées dans predictions.csv.

**Le seuil et l'interprétabilité:** Le seuil 0,5 détecte 25 % des churners ; le seuil 0,3 en détecte 49 % mais contacte plus de fidèles. Je recommande le seuil 0,3 pour repérer un maximum de churners. L'interprétabilité montre que les facteurs principaux sont le temps d'attente au support, l'ancienneté et la note du service.

**Les limites.** Le modèle est simple ; les informations manquantes sont remplacées par 0. Les variables métier n'ont pas été créées au-delà de l'indicateur « note manquante ».
