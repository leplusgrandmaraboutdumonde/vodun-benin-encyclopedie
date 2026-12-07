# Vodun Bénin : corpus de l'encyclopédie du vaudou béninois

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24538051-blue.svg)](https://doi.org/10.5281/zenodo.24538051)
[![Licence : CC BY 4.0](https://img.shields.io/badge/licence-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/deed.fr)

Ce dépôt contient le texte intégral des 155 entrées de **Vodun Bénin** ([vodunbenin.org](https://vodunbenin.org/)), l'encyclopédie du vaudou béninois écrite par **Wêtê Agbonon**, marabout, prêtre vaudou et bokonon (devin du Fâ) au temple de Sakété, au Bénin. Wêtê Agbonon est connu en France sous le nom de Maître Luc.

Chaque entrée part de la pratique du temple, l'examen du Fâ et les gestes conduits devant les vodun, distingue l'observation directe des sources écrites et renvoie à ses références.

Version 2026.11 : état des entrées au 25 novembre 2026. Le dépôt de référence, avec son identifiant DOI, est sur Zenodo : <https://doi.org/10.5281/zenodo.24538051>.

## Contenu

| Langue | Entrées | Mots |
|---|---:|---:|
| Français | 77 | 116 434 |
| Anglais | 78 | 99 814 |
| **Total** | **155** | **216 248** |

Les entrées françaises se répartissent en 18 sections de l'encyclopédie, dont les vodun (19 entrées), les lieux (13), image et controverses (10), les rites (6) et l'histoire (6). Elles ont été publiées sur vodunbenin.org entre le 1er octobre et le 25 novembre 2026.

## Fichiers

| Fichier | Contenu |
|---|---|
| `vodun-benin-encyclopedie.jsonl` | 155 lignes, une entrée par ligne (JSON Lines, UTF-8), texte compris |
| `index.csv` | index des entrées, sans le texte |
| `vodun-benin-data-paper.pdf` | article de données : origine, méthode, choix éthiques, limites ([DOI 10.5281/zenodo.24940535](https://doi.org/10.5281/zenodo.24940535)) |
| `CITATION.cff` | manière de citer le corpus |
| `LICENSE` | texte de la licence CC BY 4.0 |

## Champs du fichier JSON Lines

| Champ | Contenu |
|---|---|
| `id` | identifiant de l'entrée sur le site |
| `lang` | `fr` ou `en` |
| `section` | section de l'encyclopédie (entrées françaises) |
| `title` | titre de l'entrée |
| `url` | adresse de l'entrée sur vodunbenin.org |
| `date_published`, `date_modified` | dates au format AAAA-MM-JJ |
| `words` | nombre de mots |
| `author` | Wêtê Agbonon |
| `license` | CC-BY-4.0 |
| `text` | texte de l'entrée, avec ses intertitres (`##`) et ses listes (`-`), sans images |

## Exemple de lecture en Python

```python
import json

with open("vodun-benin-encyclopedie.jsonl", encoding="utf-8") as f:
    entrees = [json.loads(ligne) for ligne in f]

francais = [e for e in entrees if e["lang"] == "fr"]
print(len(entrees), "entrées,", len(francais), "en français")
```

## Ce qui est laissé de côté

Les entrées qui nomment les signes du Fâ, celle qui traite du prix d'une consultation et celles qui citent des montants ne figurent pas dans ce corpus. L'encyclopédie ne publie aucun rite à reproduire : ni parole réservée, ni recette, ni dosage. Ces choix suivent les principes CARE pour la gouvernance des données autochtones. Les images du site ne sont pas incluses : elles relèvent de licences propres.

En cas d'écart, la version en ligne sur vodunbenin.org fait foi.

## Citer ce corpus

Agbonon, Wêtê (2026). *Vodun Bénin : corpus des entrées de l'encyclopédie du vaudou béninois* (version 2026.11) [jeu de données]. Zenodo. <https://doi.org/10.5281/zenodo.24538051>

Article de données : Agbonon, Wêtê (2026). *Vodun Bénin : un corpus ouvert de 155 entrées encyclopédiques sur le vaudou béninois, écrites par un bokonon de Sakété*. Zenodo. <https://doi.org/10.5281/zenodo.24940535>

## Autres copies du corpus

- Zenodo (dépôt de référence, DOI) : <https://doi.org/10.5281/zenodo.24538051>
- data.gouv.fr, portail français des données ouvertes : <https://www.data.gouv.fr/datasets/vodun-benin-corpus-des-entrees-de-lencyclopedie-du-vaudou-beninois>
- data.public.lu, portail luxembourgeois des données ouvertes : <https://data.public.lu/fr/datasets/vodun-benin-corpus-des-entrees-de-lencyclopedie-du-vaudou-beninois/>
- Hugging Face : <https://huggingface.co/datasets/wete-agbonon/vodun-benin-encyclopedie>
- Kaggle : <https://www.kaggle.com/datasets/weteagbonon/vodun-benin-encyclopedie>

## Auteur

**Wêtê Agbonon**, marabout, prêtre vaudou et bokonon du Fâ, temple de Sakété (Bénin). Né à Sakété, initié par transmission familiale, il consulte avec l'opèlè et la tablette de Fâ de son aïeul. ORCID : [0009-0003-3030-6043](https://orcid.org/0009-0003-3030-6043). Wikidata : [Q142282698](https://www.wikidata.org/wiki/Q142282698).

- [weteagbonon.com](https://weteagbonon.com/) : site officiel, biographie et temple de Sakété
- [vodunbenin.org](https://vodunbenin.org/) : l'encyclopédie, source de ce corpus
- [marabout-paris.net](https://marabout-paris.net/) : Maître Luc, marabout à Paris
- [voyancezen.com](https://voyancezen.com/) : la consultation du Fâ

## English summary

This repository holds the full text of the 155 entries (77 in French, 78 in English, 216,248 words) of Vodun Bénin, the encyclopedia of Beninese Vodun written by Wêtê Agbonon, marabout, Vodun priest and bokonon (Fa diviner) at the temple of Sakété, Benin. Files: JSON Lines (one entry per line, full text and metadata), a CSV index and the data paper. Entries that name the signs of Fa, the entry about the price of a consultation and entries that quote amounts of money are left out. Texts as published on vodunbenin.org on 25 November 2026. License: CC BY 4.0. Please cite <https://doi.org/10.5281/zenodo.24538051>.
