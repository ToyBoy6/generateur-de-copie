# Générateur de copies fictives

Petite application HTML en français pour mettre en page des réponses fictives comme des exemples de copies et télécharger plusieurs variations PDF dans un fichier ZIP.

## Essayer l’application

La page est publiée sur [GitHub Pages](https://toyboy6.github.io/generateur-de-copie/).

> **Important :** chaque PDF comporte un filigrane visible « EXEMPLE SYNTHÉTIQUE — FICTIONNEL ». Les fichiers sont des documents de démonstration, pas des copies authentiques d’élèves.

## Utilisation

1. Ouvrir `index.html` dans un navigateur récent connecté à Internet.
2. Importer un PDF contenant du texte, ou coller le sujet directement. Le texte extrait d’un PDF peut être vérifié et corrigé dans le champ.
3. Saisir les réponses fictives à mettre en page. L’application ne génère pas automatiquement les réponses.
4. Choisir le titre et le nombre de variations, puis cliquer sur **Générer le ZIP**.

Les PDF scannés sans couche texte ne peuvent pas être extraits automatiquement : collez leur contenu dans le champ du sujet. Le sujet et les réponses sont traités localement dans le navigateur et ne sont pas envoyés à un serveur. Les bibliothèques PDF.js, jsPDF, JSZip et les polices sont chargées depuis des CDN publics ; une connexion Internet est donc nécessaire à leur chargement.

## Fichiers

- `index.html` — application autonome, styles, import PDF, mise en page et export ZIP.
