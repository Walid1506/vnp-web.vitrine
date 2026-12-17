# VNP-WEB : version vitrine initiale (archive)

> ⚠️ **Dépôt archivé.** Le projet continue dans **[Walid1506/VNP-WEB](https://github.com/Walid1506/VNP-WEB)**.

Ce dépôt est un instantané, daté du 26 mars 2026, de la branche `vitrine` du site VNP-WEB : la version qui stockait encore les données dans une base **SQLite** locale (`better-sqlite3`).

Ensuite, dans le dépôt principal, le projet a :

- migré la persistance vers **Supabase**, pour le déploiement sur Vercel (le système de fichiers y est éphémère) ;
- sécurisé les routes serveur (validation, échappement HTML) ;
- corrigé la navigation multilingue et documenté l'installation.

Je le garde pour l'historique de cette étape de migration. Pour lire le code et l'installer, voir [VNP-WEB](https://github.com/Walid1506/VNP-WEB#readme).

## Stack de cette version

Nuxt 4, Vue 3, @nuxtjs/i18n (FR / EN / NL), Tailwind CSS, Nodemailer, Brevo, **better-sqlite3**.

## Auteur

Walid ALI ([@Walid1506](https://github.com/Walid1506))
