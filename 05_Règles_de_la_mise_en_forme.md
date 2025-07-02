La mise en forme permet de générer certains champs manquants et corriger certaines valeurs de champs existants

## Générer des valeurs par défaut pour certains champs manquants
* `id_ban_commune` : uuid proposé par la BAN
* `id_ban_toponyme` : uuid généré aléatoirement (identique pour les lignes avec la même voie_nom)
* `id_ban_adresse` : uuid généré aléatoirement (identique pour les numéros avec plusieurs positions)
* `commune_insee` : rempli s'il est présent dans la cle_interop
* `commune_nom` : rempli à partir du commune_insee (même si calculé)
* `date_der_maj` : rempli avec la date du jour

## Peut améliorer certaines valeurs de champs existants qui ne sont pas optimales :
* `date_der_maj` : transforme la date au bon format yyyy-MM-dd si elle est reconnue