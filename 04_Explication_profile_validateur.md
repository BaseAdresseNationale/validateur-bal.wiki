La validation d'un fichier BAL sur la validateur ce fait de paire avec un profil.

Un profil détermine si les warnings remonté par le validateur sont des erreurs, des avertissement ou des informations

## Les différents profils

Il y a un profil par format de BAL (sauf 2 pour le format 1.3)
- `1.1-strict`(deprecated)
- `1.2-strict`(deprecated)
- `1.3-strict`(deprecated)
- `1.3-relax`(relax)
- `1.3`
- `1.4`

> Les profiles `deprecated` ne sont plus utilisé en production

> Les profiles `relax` met en forme le header en miniscule et supprime les espaces de chaques champs

## Erreur et avertissements des profils

On ne décrit que les profile utilisé pour ne pas surcharger la documentation

### 1.3-relax (relax)

#### Erreurs
`cle_interop.structure_invalide`,
`cle_interop.commune_invalide`,
`cle_interop.numero_invalide`,
`voie_nom.valeur_manquante`,
`voie_nom.trop_court`,
`voie_nom.trop_long`,
`voie_nom.caractere_invalide`,
`numero.valeur_manquante`,
`numero.type_invalide`,
`numero.trop_grand`,
`suffixe.debut_invalide`,
`suffixe.trop_long`,
`commune_insee.commune_invalide`,
`x.valeur_invalide`,
`y.valeur_invalide`,
`long.valeur_invalide`,
`lat.valeur_invalide`,
`row.incoherence_numero`,
`row.commune_manquante`,
`row.longlat_vides`,
`row.longlat_invalides`,
`row.adresse_incomplete`,
`field.voie_nom.missing`,
`field.numero.missing`,
`rows.empty`,