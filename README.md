# Veille SEO/GEO pour Claude

Plugin Claude : le top 10 des actualités SEO/GEO des 7 derniers jours, avec titre,
résumé et lien.

## Installer

1. Ajouter la marketplace : Claude, « Plug-ins », « Ajouter », « Ajouter une
   marketplace », `nocode-factory/plugin-whitelynx-veille-info`, « Synchro »
2. Installer `veille-info` depuis cette marketplace
3. Activer la synchronisation automatique de la marketplace, pour recevoir les
   mises à jour
4. Connecter Slack et X, si besoin : « Plug-ins », « Connecteurs »

## Programmer

Créer une tâche planifiée, chaque lundi, avec ce texte :

```
Fais la veille SEO/GEO de la semaine avec le skill veille-info.
Canal Slack : #nom-du-canal
Sources :
https://searchengineland.com/
https://www.seroundtable.com/
https://www.abondance.com/
```

Ajouter ou retirer une source : une ligne à modifier dans la tâche. Un compte X
s'ajoute de la même façon (`https://x.com/compte`) et demande un connecteur X.
Sans liste, le plugin utilise `plugins/veille-info/skills/veille-info/sources.md`.

## Publier une mise à jour

1. Modifier le plugin et augmenter `version` dans
   `plugins/veille-info/.claude-plugin/plugin.json`
2. Vérifier : `claude plugin validate .`
3. Tester, puis fusionner sur `main` : la version part chez tous les utilisateurs

Ce dépôt est public : aucune clé, aucun mot de passe, aucune donnée de client.
