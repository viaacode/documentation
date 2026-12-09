---
title: VIAA Metadatamodel
nav_order: 1
---
# VIAA Metadatamodel

Hier vind je alle informatie over het gebruiken van het _VIAA-metadatamodel_, het metadatamodel dat momenteel in gebruik is bij meemoo.

!!! note

    Wij werken momenteel aan [nieuwe metadatamodellen](../knowledge-graph/index.md) in kader van de [meemoo Knowledge Graph](https://meemoo.be/nl/publicaties/metadataroadmap-de-route-naar-een-verbeterde-metadatainfrastructuur). Het _VIAA-metadatamodel_ zal nog een aantal jaar ondersteund worden, maar wordt op termijn uitgefaseerd.

1. Velden in het metadatamodel:
   1. [Algemeen](algemeen.md)
   2. [Registratie van analoge dragers](registratie.md)
   3. [Digitaliseringsproces](digitalisering.md)
2. [Datatypes](datatypes.md)
3. [Licenties](licenties.md)

In het kader van de overeenkomst wordt uitgegaan van het invullen van minimaal volgende velden:

- [dc_identifier_localid](algemeen.md#hoofd-lokale-cp-id) of [dc_identifier_localids](algemeen.md#overige-lokale-cp-id): lokale ID('s)
- [dc_title](algemeen.md#dc_title) <!-- TODO: Resolve local link `algemeen.md#dc_title`; target anchor is missing. -->
  - Programma: reekstitel (indien materiaal deel is van reeks of coherent geheel van items)
  - Itemtitel: titel van te beschrijven archiefitem
- Datering: productiedatum ([dcterms_created](algemeen.md#datum-creatie)) en/of gebruiksdatum (bv. datum eerste uitzending; [dcterms_issued](algemeen.md#datum-uitgave--uitzending)) <!-- TODO: Resolve local link `algemeen.md#datum-uitgave%2D%2Duitzending`; target anchor is missing. -->
- [dc_creators](algemeen.md#maker): producent / maker (indien gekend)
- Beschrijving: summiere beschrijving in tekst (tijdsgebaseerde annotatie optioneel; [dc_description](algemeen.md#hoofdbeschrijving)) of een minimum van 5 trefwoorden die de inhoud van het item beschrijven (onder te brengen in [dc_subjects](algemeen.md#trefwoorden))
- [dc_languages](algemeen.md#taal): taal van het item
- [dc_rights_rightsOwners](algemeen.md#auteursrechthouder): rechthebbende (indien gekend)
- [dc_rights_comment](algemeen.md#opmerkingen-rechten): gebruiksbeperkingen indien van toepassing (afwijking van de standaard policy: mag gebruikt worden voor meemoo doelgroepen conform de overeenkomst)
