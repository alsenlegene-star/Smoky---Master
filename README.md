# SMOKY MASTER — version sans budget (socle de départ)

## Inclus
- Site Next.js responsive avec identité noire/bleu électrique.
- 4 langues : français, anglais, créole haïtien, espagnol.
- Pages outils et tarifs indicatifs.
- Routes serveur préparées pour connecter un modèle de chat OpenAI.
- Aucun appel API payant si `OPENAI_API_KEY` est absent.
- Génération d'images volontairement désactivée pour éviter les frais.
- Schéma SQL de départ pour Supabase (comptes et historique), à configurer avant utilisation réelle.

## Lancer localement
Prérequis : ordinateur avec Node.js 20+.
1. `npm install`
2. Copier `.env.example` en `.env.local`
3. `npm run dev`
4. Ouvrir `http://localhost:3000`

## Comptes utilisateurs
Pour créer une vraie authentification sans frais au départ :
1. Créer un projet Supabase sur son offre gratuite.
2. Copier l'URL du projet et la clé anon/public dans `.env.local`.
3. Dans SQL Editor, exécuter `supabase-schema.sql`.
4. Ajouter ensuite les écrans d'authentification reliés à Supabase. Le formulaire actuel est un emplacement de démonstration, il ne crée pas de compte.

## IA
- Le chat est branché côté serveur sur OpenAI Responses si une clé API est ajoutée.
- Sans clé, il renvoie un message indiquant que l'IA n'est pas activée, sans coût.
- La génération d'images est désactivée dans cette version afin d'éviter des frais.
- Une API OpenAI n'est pas gratuite du fait de posséder ChatGPT. Pour un lancement à 0 $, utiliser plus tard un fournisseur offrant réellement un quota gratuit et vérifier ses limites, conditions et disponibilité géographique avant connexion.

## Limites honnêtes
Ce n'est pas encore un site publié. Pas de domaine, hébergement, comptes réellement opérationnels, panneau propriétaire sécurisé, paiements, e-mails/SMS, ni application mobile publiée. Ne pas proposer les plans tarifaires comme des abonnements achetables avant intégration complète.
