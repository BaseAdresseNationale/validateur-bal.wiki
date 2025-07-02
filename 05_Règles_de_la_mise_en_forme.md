La mise en forme permet de générer certains champs manquants et corriger certaines valeurs de champs existants

## Liste des champs généré lorsqu'il ne sont pas présent
* `id_ban_commune` uuid proposé par la BAN via l'url https://plateforme.adresse.data.gouv.fr/api/district/cog/{codeINSEE}
* `id_ban_toponyme` uuid généré aléatoirement, les lignes avec le même `voie_nom` auront les mêmes uuid
* `id_ban_adresse` uuid généré aléatoirement, les lignes avec le même `voie_nom` et `numero` auront les mêmes uuid
* `commune_insee` rempli s'il est présent dans la `cle_interop`
* `commune_nom` rempli à partir du `commune_insee` (même si calculé avec le `cle_interop`)
* `date_der_maj` rempli avec la date du jour

## Peut améliorer certaines valeurs de champs existants qui ne sont pas optimales :
* `date_der_maj` transforme la date au bon format yyyy-MM-dd si elle est reconnue