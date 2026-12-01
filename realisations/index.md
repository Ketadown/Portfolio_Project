---
title: "Mes Réalisations Professionnelles"
---

# Mes Réalisations Professionnelles

Retrouvez ci-dessous l'ensemble des situations professionnelles, projets d'atelier et missions de stage réalisés au cours de mon BTS SIO.

---

{% assign candidates = site.pages | where_exp: "p", "p.path contains 'realisations/'" | sort: "path" -%}
{%- assign fiches = "" | split: "" -%}
{%- for p in candidates -%}
  {%- assign dir_prefix = p.path | slice: 0, 13 -%}
  {%- assign name_prefix = p.name | slice: 0, 6 -%}
  {%- assign ext = p.name | slice: -3, 3 -%}
  {%- if dir_prefix == "realisations/" and name_prefix == "fiche_" and ext == ".md" -%}
    {%- assign fiches = fiches | push: p -%}
  {%- endif -%}
{%- endfor -%}

{% if fiches.size > 0 %}
{%- assign groupes = fiches | group_by: "bloc" -%}
{%- for groupe in groupes -%}
  {%- if groupe.name != "" %}

## {{ groupe.name }}

{% for fiche in groupe.items -%}
* **[{{ fiche.title | default: fiche.name }}]({{ fiche.url | relative_url }})**
{%- if fiche.cadre %}
  * *Cadre :* {{ fiche.cadre }}
{%- endif -%}
{%- if fiche.technologies %}
  * *Technologies :* {{ fiche.technologies }}
{%- endif -%}
{%- if fiche.competences %}
  * *Compétences mobilisées :* {{ fiche.competences }}
{%- endif %}
{% endfor %}
  {%- endif -%}
{%- endfor -%}

{%- for groupe in groupes -%}
  {%- if groupe.name == "" %}

## Autres réalisations

{% for fiche in groupe.items -%}
* **[{{ fiche.title | default: fiche.name }}]({{ fiche.url | relative_url }})**
{%- if fiche.cadre %}
  * *Cadre :* {{ fiche.cadre }}
{%- endif -%}
{%- if fiche.technologies %}
  * *Technologies :* {{ fiche.technologies }}
{%- endif -%}
{%- if fiche.competences %}
  * *Compétences mobilisées :* {{ fiche.competences }}
{%- endif %}
{% endfor %}
  {%- endif -%}
{%- endfor -%}
{% else %}
*Aucune fiche de réalisation n'a encore été ajoutée.*
{% endif %}

---

## Ajouter une nouvelle réalisation

Pour documenter une nouvelle réalisation :
1. Dupliquez le modèle [fiche_situation_template.md](../templates/fiche_situation_template.html) dans un sous-dossier de `realisations/` en le nommant `fiche_<nom>.md` (par exemple `realisations/support/fiche_ticketing.md`).
2. Renseignez les métadonnées YAML (*front matter*) en haut du fichier (`title`, `bloc`, `cadre`, `technologies`, `competences`).
3. Cette page d'index se mettra à jour **automatiquement** lors de la génération Jekyll (en local via Docker ou en ligne sur GitHub Pages).
