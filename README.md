---
license: cc-by-4.0
language:
- fr
- en
pretty_name: "Vodun Bénin : corpus de l'encyclopédie du vaudou béninois"
size_categories:
- n<1K
tags:
- vodun
- vaudou
- voodoo
- benin
- fa-divination
- religion
- encyclopedia
- african-studies
configs:
- config_name: default
  data_files:
  - split: train
    path: vodun-benin-encyclopedie.jsonl
---

# Vodun Bénin : corpus des entrées de l’encyclopédie du vaudou béninois

Version 2026.11. Textes arrêtés au 25 novembre 2026. Licence CC BY 4.0.

## Ce que contient ce corpus

Le texte de 155 entrées de Vodun Bénin, l’encyclopédie du vaudou béninois écrite par Wêtê Agbonon : 77 en français et 78 en anglais, environ 216 000 mots. Chaque entrée part de ce qui se fait au temple de Sakété, l’examen du Fâ et les gestes conduits devant les vodun, puis nomme ses sources écrites. Les textes décrivent les vodun, le Fâ, les rites, les sociétés, les lieux, l’histoire, la langue et la vie quotidienne du vaudou au Bénin.

## L’auteur

Wêtê Agbonon est né à Sakété, au Bénin. Initié par transmission familiale, il est prêtre vaudou et bokonon du Fâ depuis plus de trente ans. Il consulte avec l’opèlè et la tablette de Fâ de son aïeul. Il est apparu dans un reportage de France 24 en janvier 2026. ORCID : 0009-0003-3030-6043.

## Ses sites

Wêtê Agbonon est connu en France sous le nom de Maître Luc.

- [Vodun Bénin, l’encyclopédie du vaudou béninois](https://vodunbenin.org/) : la source de ce corpus.
- [Wêtê Agbonon, site officiel](https://weteagbonon.com/) : sa biographie, le temple de Sakété et la façon de lui écrire.
- [Maître Luc, marabout à Paris](https://marabout-paris.net/) : le nom sous lequel on le consulte en France.
- [Marabout africain sérieux : la consultation du Fâ](https://voyancezen.com/) : l’examen du Fâ et les gestes conduits au temple de Sakété.

## Fichiers

- `vodun-benin-encyclopedie.jsonl` : une entrée par ligne.
- `index.csv` : la liste des entrées (identifiant, langue, section, titre, adresse, dates, nombre de mots).
- `README.md` : cette notice.

## Champs du fichier JSON Lines

| Champ | Contenu |
| --- | --- |
| id | identifiant de l’entrée sur le site |
| lang | fr ou en |
| section | section de l’encyclopédie (entrées françaises) |
| title | titre de l’entrée |
| url | adresse de l’entrée sur vodunbenin.org |
| date_published, date_modified | dates au format AAAA-MM-JJ |
| words | nombre de mots |
| author | Wêtê Agbonon |
| license | CC-BY-4.0 |
| text | texte de l’entrée, avec ses intertitres (##) et ses listes (-), sans images |

## Ce qui est laissé de côté

Les entrées qui nomment les signes du Fâ, celle qui traite du prix d’une consultation et celles qui citent des montants ne figurent pas dans ce corpus. L’encyclopédie ne publie ni parole réservée, ni recette, ni dosage.

## Source

Les entrées sont publiées et tenues à jour sur https://vodunbenin.org/ : le site fait foi en cas d’écart.

## Dépôt de référence

Le même corpus est déposé sur Zenodo avec un DOI : https://doi.org/10.5281/zenodo.24538051

## Citer ce corpus

Agbonon, Wêtê (2026). Vodun Bénin : corpus des entrées de l’encyclopédie du vaudou béninois (version 2026.11) [jeu de données]. Zenodo. https://doi.org/10.5281/zenodo.24538051

## English summary

This dataset gathers the text of 155 entries from Vodun Bénin, an online encyclopedia of Beninese Vodun written by Wêtê Agbonon, a Vodun priest and Fa diviner (bokonon) at the temple of Sakété, Benin: 77 entries in French and 78 in English, about 216,000 words. Each entry starts from temple practice and names its written sources. Entries that name the signs of Fa, the entry about the price of a consultation and entries that quote amounts of money are left out. Texts as published on vodunbenin.org on 25 November 2026, released under CC BY 4.0. One JSON Lines file (one entry per line), a CSV index and this notice.
