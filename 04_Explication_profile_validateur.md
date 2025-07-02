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

### 1.1-strict (deprecated)

#### Erreurs
`cle_interop.valeur_manquante`,
  `cle_interop.casse_invalide`,
  `cle_interop.structure_invalide`,
  `cle_interop.commune_invalide`,
  `cle_interop.voie_invalide`,
  `cle_interop.voie_non_renseignee`,
  `cle_interop.numero_invalide`,
  `cle_interop.numero_prefixe_manquant`,
  `voie_nom.valeur_manquante`,
  `voie_nom.caractere_invalide`,
  `voie_nom_@@.caractere_invalide`,
  `numero.valeur_manquante`,
  `numero.contient_prefixe`,
  `numero.type_invalide`,
  `suffixe.debut_invalide`,
  `position.valeur_invalide`,
  `x.valeur_invalide`,
  `x.separateur_decimal_invalide`,
  `y.valeur_invalide`,
  `y.separateur_decimal_invalide`,
  `long.valeur_invalide`,
  `long.separateur_decimal_invalide`,
  `lat.valeur_invalide`,
  `lat.separateur_decimal_invalide`,
  `source.valeur_manquante`,
  `date_der_maj.valeur_manquante`,
  `date_der_maj.date_invalide`,
  `row.incoherence_numero`,
  `row.position_manquante`,
  `row.adresse_incomplete`,

  `field.cle_interop.missing`,
  `field.commune_nom.missing`,
  `field.uid_adresse.missing`,
  `field.voie_nom.missing`,
  `field.numero.missing`,
  `field.suffixe.missing`,
  `field.position.missing`,
  `field.long.missing`,
  `field.lat.missing`,
  `field.x.missing`,
  `field.y.missing`,
  `field.source.missing`,
  `field.date_der_maj.missing`,

  `file.encoding.non_standard`,
  `file.delimiter.non_standard`,
  `file.linebreak.non_standard`