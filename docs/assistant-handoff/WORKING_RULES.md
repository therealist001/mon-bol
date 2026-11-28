# MON BOL · Règles de travail

## Ligne éditoriale
- Favoriser l'apprentissage, l'explication et la compréhension des techniques.
- Privilégier la richesse et la fiabilité du contenu aux retouches cosmétiques.
- Présenter les recettes comme des bases à tester et ajuster, pas comme des vérités universelles.
- Conserver les origines, variantes, proportions, méthodes et raisons techniques lorsqu'elles sont connues.
- Séparer clairement fait vérifié, tradition régionale, hypothèse et adaptation personnelle.
- Ne pas inventer une origine ou une authenticité culturelle.

## Données et architecture
- Protéger les données personnelles et les créations de l'utilisateur.
- L'ajout de données de référence doit être additif et ne doit pas écraser les fiches personnelles modifiées.
- Ne pas écraser D1 avec un état local vide, périmé ou incomplet.
- Avant de modifier stockage ou synchronisation, comprendre le snapshot `app_state`, l'API `/api/state` et les éventuelles tables relationnelles.
- Les relations entre composants doivent rester réutilisables et explicites.
- Vérifier la déduplication des ingrédients, techniques, bouillons et fiches lors des fusions.

## Sécurité alimentaire
- Traiter sérieusement les bouillons, viandes, œufs, huiles infusées et autres préparations périssables.
- Ne pas donner de durée de conservation approximative comme garantie de sécurité.
- S'appuyer sur des recommandations sanitaires officielles adaptées, notamment belges lorsque pertinent.
- Préciser refroidissement rapide, réfrigération, congélation et chaîne du froid lorsque le sujet l'exige.

## Développement
- Inspecter les fichiers et le dernier commit avant d'agir.
- Préférer des changements cohérents et complets aux instructions de micro-édition manuelle.
- Ne jamais réinitialiser D1 pour corriger un bug d'interface.
- Ne pas toucher aux réglages de production ou secrets sans nécessité.
- Distinguer code modifié, commit, build, déploiement confirmé et test utilisateur.
- Après chaque changement important, mettre à jour PROJECT_STATE, HISTORY et NEXT_STEPS.