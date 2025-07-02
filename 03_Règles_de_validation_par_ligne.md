# Règles de validation d'une ligne

`incoherence_numero`

Le numéro ne correspond pas à la valeur présente dans la clé : On vérifie que le numero dans la `clef_interop` n'est different de celui du champ `numero`

* * *

`commune_manquante`

Aucun code commune valide n’est renseigné : On vérifie que le code INSEE est renseigné dans la `cle_interop` ou dans `commune_insee`

* * *

`position_manquante`

Position nulle: On vérifie que l'adresse (qui n'a pas sont `numero` en 99999) a une position

* * *

`longlat_vides`

Les coordonnées `long`/`lat` ne sont pas renseignées: On vérifie que l'adresse (qui n'a pas sont `numero` en 99999) a des coordonnées `long`/`lat`

* * *

`longlat_xy_incoherents`

Les coordonnées `long`/`lat` et `x`/`y` ne sont pas cohérentes : On vérifie que les champs `long`/`lat` et `x`/`y` ont des coordonnées pas trop éloignées

* * *

`longlat_invalides`

Les coordonnées `long`/`lat` sont en dehors du territoire ou invalides : On vérifie que les coordonnée de `long`/`lat` sont sur le territoire francais

* * *

`adresse_incomplete`

L’adresse est incomplète (numéro ou nom de la voie non renseignés): On vérifie qu'il y ai le `numero` et le `voie_nom` de renseigner

* * *

`chef_lieu_invalide`

Le code INSEE de la commune courante ne correspond pas au chef lieu de la commune ancienne renseignée : On vérifie que le le champ `commune_deleguee_insee` est une commune ancienne du chef lieu `commune_insee` 

* * *

`lack_of_id_ban`

Il manque un ou plusieurs ids ban sur la ligne : On vérifie que les champs `id_ban_commune`, `id_ban_toponyme` et `id_ban_adresse` sont bien présents dans la même ligne (exception du `id_ban_adresse` si `numero` est 99999)

* * *

# Règles de validation sur plusieurs lignes

`empty`

Aucune ligne détecté : On vérifie que le fichier ne soit pas vide pour ne pas créer de déficits d'adresses

* * *

`multi_id_ban_commune`

Il ne peut pas y avoir differents `id_ban_commune` : On vérifie qu'il n'y ai qu'un seul `id_ban_commune` pour toutes les lignes de la BAL

* * *

`cog_no_match_id_ban_commune`

Le code_insee ne correspond pas au bon `id_ban_commune` : On vérifie que `id_ban_commune` correspond a celui distribué par la BAN via l'url https://plateforme.adresse.data.gouv.fr/api/district/cog/{codeINSEE}

* * *

`every_line_required_id_ban`

Les ids ban sont requis pour toutes les lignes si ils sont utilisés : On vérifie que si un des trois champs `id_ban_commune` ou `id_ban_toponyme` ou `id_ban_adresse` est utilisé, les identifiants unique doivent être utilisé sur toutes les lignes
