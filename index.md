---
title: "Prénom NOM"
description: "Étudiant(e) en BTS SIO — Option [SISR / SLAM]"
# Remplacez le chemin ci-dessous par votre photo de profil (ex : /assets/img/ma_photo.jpg)
avatar: "/assets/img/logo_btssio.webp"
avatar_alt: "Logo BTS SIO — Lycée Henri Matisse Cugnaux"
# Vos coordonnées et liens (propagés automatiquement dans l'en-tête et le menu du site)
ville: "Cugnaux / Toulouse"
email: "prenom.nom@exemple.fr"
linkedin: "https://www.linkedin.com/in/votre-profil"
github: "https://github.com/lynjadev"
cv_url: "https://votre-lien-cv.fr"
---

## Profil

Étudiant(e) en **BTS Services Informatiques aux Organisations (BTS SIO)** — option **[SISR / SLAM]** au **Lycée Henri Matisse (Cugnaux)**.

Passionné(e) par **[l'administration des systèmes et réseaux / le développement d'applications et la conception logicielle]** ainsi que par la **cybersécurité**, je développe mes compétences techniques et méthodologiques à travers mes projets d'atelier de professionnalisation, mes travaux pratiques et mes périodes de stage en entreprise.

---

## Parcours académique

* **2024 – 2026 : BTS SIO (Option [SISR / SLAM])** — *Lycée Henri Matisse, Cugnaux*
  * Administration des systèmes et réseaux, gestion de parc, développement et cybersécurité.
* **2024 : Baccalauréat [Général / STI2D / Pro SN-CIEL]** — *[Nom du lycée, Ville]*
  * Mention *[À compléter]*

---

## Expériences professionnelles et stages

### Stage de 2e année — *[Nom de l'entreprise]* *(À venir / Dates)*
* **Missions principales :**
  * *[Exemple : Mise en place d'une infrastructure réseau segmentée / Développement d'un module métier]*
  * *[Lien vers la fiche de réalisation correspondante]*

### Stage de 1re année — *Clinique Sainte-Anne (Montpellier)* *(Mai 2025)*
* **Missions principales :**
  * Automatisation du déploiement de l'agent GLPI par GPO Active Directory et remontée d'inventaire.
  * Voir la réalisation : [Déploiement d'un agent GLPI](./realisations/gestion_de_parc/fiche_glpi.html)

---

## Projet professionnel

À l'issue de mon BTS SIO, je souhaite :
* **Poursuite d'études :** Intégrer une **Licence Professionnelle / un Bachelor** en *[Administrateur Systèmes, Réseaux et Sécurité / Conception et Développement d'Applications]* afin d'approfondir mes compétences.
* **Objectif métier :** Devenir *[Administrateur Systèmes & Réseaux / Développeur Full-Stack / Technicien Cybersécurité]*.

---

## Contact et liens utiles

{%- if page.cv_url contains '://' -%}
  {%- assign cv_href = page.cv_url -%}
{%- else -%}
  {%- assign cv_href = page.cv_url | relative_url -%}
{%- endif %}

* **CV en ligne :** [Consulter mon CV]({{ cv_href }}) *(modifiez `cv_url` en haut de ce fichier, ou pointez vers un PDF local ex. `/assets/cv.pdf`)*
* **LinkedIn :** [{{ page.linkedin | remove: 'https://' | remove: 'http://' }}]({{ page.linkedin }})
* **GitHub :** [{{ page.github | remove: 'https://' | remove: 'http://' }}]({{ page.github }})
* **Email :** [{{ page.email }}](mailto:{{ page.email }})
