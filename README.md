

# ORVYN

<table>
  <tr>
    <td width="30%" align="center" valign="middle">
      <img src="Assets/Logo.png" width="100%" alt="Logo ORVYN">
    </td>
    <td width="70%" valign="middle">
      <h2>Discover. Enrich. Connect.</h2>
      <p>ORVYN est un écosystème dédié à la recherche, à la constitution et à l’enrichissement de bases de données fournisseurs et professionnelles.</p>
      <p>Il regroupe trois modules complémentaires couvrant l'identification des entreprises, l'enrichissement de leurs données et la recherche de contacts professionnels.</p>
      <p><strong>M1</strong> · Discovery<br><strong>M2</strong> · Enrichment<br><strong>M3</strong> · Contacts</p>
    </td>
  </tr>
</table>

## Modules

### M1 · Discovery

<p align="center">
  <img src="Assets/M1.jpg" width="100%" alt="M1 - Discovery">
</p>

### M1-ORVYN — Recherche et sélection d'entreprises

M1-ORVYN est le premier module de l'écosystème ORVYN. Il permet d'identifier, de filtrer et de classer des entreprises françaises à partir de critères géographiques et sectoriels, en utilisant l'API publique Recherche d'entreprises.

**Fonctionnalités principales :**
- Recherche d'entreprises par régions et départements.
- Filtrage par activités NAF, organisées par sections, divisions et codes.
- Validation du siège social selon le département et l'activité principale.
- Collecte des établissements secondaires disponibles.
- Déduplication des établissements à partir du SIRET.
- Classification des établissements dans les bases Nexus : `Active`, `Archive` et `Cache`.
- Suivi de la progression, gestion des erreurs et arrêt contrôlé des recherches.
- Export des nouveaux sièges sociaux actifs au format Excel.
- Préparation du transfert des résultats vers M2-ORVYN.

**Principe fondamental : identifier et sélectionner les établissements selon des critères précis, tout en conservant leur traçabilité.**

**Technologies :** Python, PySide6, QtWebEngine, HTML, CSS, JavaScript, SQLite et OpenPyXL.

### M2 · Enrichment

<p align="center">
  <img src="Assets/M2.jpg" width="100%" alt="M2 - Enrichment">
</p>

### M2-ORVYN — Enrichissement des données d’entreprises

M2-ORVYN est le deuxième module de l'écosystème ORVYN. Il importe les fichiers Excel générés par M1 et enrichit chaque établissement individuellement à partir de son **SIRET**.

**Fonctionnalités principales :**
- Import des fichiers Excel provenant de M1.
- Enrichissement des données via l'API publique Recherche d'entreprises.
- Collecte financière avec le **FDE** : 11 indicateurs financiers.
- Collecte juridique avec le **JDE** : 14 champs juridiques.
- Conservation de l'historique et des dates de collecte avec les bases SQLite Nexus.
- Exécution parallèle des moteurs, avec pause, reprise et suivi de progression.
- Export des résultats dans un classeur Excel structuré en deux feuilles : `Juridique` et `Financier FDE`.

**Principe fondamental : un traitement individualisé par SIRET, avec traçabilité des données et aucune valeur inventée.**

**Technologies :** Python, PySide6, SQLite, API Recherche d'entreprises et OpenPyXL.

### M3 · Contacts (en développement)

<p align="center">
  <img src="Assets/M3.png" width="100%" alt="M3 - Contacts">
</p>

### M3-ORVYN — Recherche et qualification des contacts professionnels

M3-ORVYN est le troisième module d'ORVYN, dédié à la recherche, à l'attribution et à la vérification des coordonnées professionnelles des entreprises.

**Fonctionnalités principales :**
- Recherche automatisée de téléphones, e-mails, sites web et réseaux sociaux.
- Identification et attribution des coordonnées aux bonnes entreprises.
- Croisement de plusieurs sources pour renforcer la fiabilité.
- Qualification selon quatre verdicts : `CONFIRME`, `A_VERIFIER`, `NON_VERIFIE`, `REJET`.
- Traçabilité des sources et conservation des preuves.
- Génération de rapports Excel détaillés et contrôles qualité automatisés.

**Principe fondamental : la précision avant le volume.**

---

<p align="center">
  <em>ORVYN · Discover. Enrich. Connect.</em>
</p>

