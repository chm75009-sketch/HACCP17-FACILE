# RETEX — Incident du 4 décembre 2026

Le 4 décembre, j'ai mis en ligne en pleine journée une mise à jour de sécurité d'une application web partagée entre plusieurs téléphones et un PC (clé déplacée dans la séance, documents chiffrés sur l'appareil). Je l'avais essayée sur le chiffrement seulement, jamais avec deux appareils décalés ni avec une base de documents qui ne s'ouvre pas.

Résultat : le partage a pris une base de documents vide ou illisible pour une suppression volontaire, et a effacé du serveur, pour tous les appareils, 193 documents (pièces d'identité, permis, fiches signées). Dans le même temps, une copie ancienne des fiches, renvoyée par un appareil en retard, a écrasé les réponses de 16 salariés. Le serveur ne gardait aucune sauvegarde : rien n'a pu être récupéré.

Les leçons : ne jamais mettre à jour en journée sur des données vivantes ; essayer deux appareils décalés et une base qui ne s'ouvre pas ; ne jamais tenir une base vide pour une suppression voulue ; garder des sauvegardes et une corbeille sur le serveur avant toute mise à jour.
