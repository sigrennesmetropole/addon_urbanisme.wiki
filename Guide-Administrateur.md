# Principe de fonctionnement


# Installation

## ?

## Table contenant les renseignements d'urbanisme à la parcelle

Cette table contient les informations issues du croisement des couches contenant des zonages d'urbanisme avec les parcelles cadastrales.

* numero = 
* nom_theme = codification du type de règlement d'urbanisme
* code_commune = code INSEE de la commune
* id_parc = identifiant complet de la parcelle cadastrale
* oid_plu =
* libelle = Texte indiquant la contrainte induite par le règlement d'urbanisme
* libelle_html = idem mais au format HTML
* commentaire = commentaire administrateur sur le traitement de croisement

```sql
CREATE TABLE renseign_urba
(
  numero character varying(12) NOT NULL,
  nom_theme character varying(20) NOT NULL,
  code_commune character varying(5) NOT NULL,
  id_parc character varying(15) NOT NULL,
  oid_plu integer NOT NULL,
  libelle character varying(1000) NOT NULL,
  libelle_html character varying(1000) NOT NULL,
  commentaire character varying(255) NOT NULL
)
WITH (
  OIDS=FALSE
);
```