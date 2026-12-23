# Agn-s-g.od-motor — copie de Mahamat

## À quoi correspond ce code
Dépôt lourd (environ 25 Mo) de **Genesis·Decoder** : une dizaine de versions HTML autonomes (v3 à v11 à la racine, v12/v13 dans `Othercodebyotheria/`) d'un « moteur perpétuel » de lecture assistée par IA de la Genèse et de l'Ancien Testament, partant de l'idée de Laurent que E = mc² émergerait de Genèse 1:1-3. Le moteur établit une méthode (bootstrap), lit les versets sous plusieurs « angles » d'analyse, note chaque lecture, détecte « découvertes », similitudes et inventions, génère des images pour les meilleurs scores, et persiste tout en IndexedDB. Le `readme.md` (25 Ko) documente chaque version et ses différences. Le dépôt contient aussi une image PNG de 5,5 Mo et une vidéo MP4 de 19 Mo sur le même thème, non lues ici.

On s'en sert ainsi : 1) ouvrir `genesis·decoder-v11.html` dans le navigateur ; 2) coller ses clés Agnes, « Valider les clés » ; 3) cliquer « DÉMARRER LE MOTEUR » et suivre les onglets En direct / Découvertes / Similitudes / Inventions / Synthèse / Images ; 4) Pause ou Stop pour arrêter la boucle.

Clés API : Agnes uniquement (`apihub.agnes-ai.com/v1`, `agnes-2.5-flash` texte, `agnes-image-2.1-flash` images), endpoint et modèles modifiables dans les paramètres. Limites visibles : boucle potentiellement infinie qui consomme du quota en continu, résultats spéculatifs non vérifiés scientifiquement (le readme reconnaît des limites), très nombreuses versions, et médias lourds dans le dépôt. Une mention type clé courte vue dans un placeholder d'une ancienne version, pas une clé complète.

Utilité pour Mahamat : franchement pas prioritaire pour Vitrine IA, les manettes ou l'outil autonome commercial ; seule l'architecture « boucle d'analyse notée + mémoire locale + rotation de clés » peut inspirer un agent de recherche, à reprendre plus tard si besoin.

## Fonctionnalités (d'après l'origine)
Voir description ci-dessus et README d'origine s'il existe. Ne pas supposer de fonction non présente dans les fichiers.

## Comment le lancer
HTML autonome : ouvrir le fichier .html principal dans le navigateur (téléphone ou PC), coller tes clés Agnes/Mistral dans les réglages de l'outil, jamais dans le code.

## Prérequis et clés
- Clés API Agnes et/ou Mistral de Mahamat, à coller uniquement dans les réglages de l'outil ou en variable locale, jamais en dur dans le code, jamais dans GitHub.
- Connexion internet pour les API Agnes/Mistral, sauf moteur local.
- Respecter les quotas fournisseurs : parallélisme oui, contournement non.

## Origine exacte
- Auteur : Laurent Voanh
- Dépôt d'origine : laurentvoanhofficiel-jpg/Agn-s-g.od-motor
- Lien source : https://github.com/laurentvoanhofficiel-jpg/Agn-s-g.od-motor
- Copie prévue : https://github.com/mahamattahir37200-spec/Agn-s-g.od-motor
- Date de copie préparée : 17 décembre 2026
- Licence écrite dans le dépôt d'origine : aucune détectée. Autorisation publique de copier et améliorer rapportée par Mahamat (vidéos TikTok de Laurent) ; trace à conserver. Usage personnel de Mahamat, pas de vente du code, pas de publication sous le nom de Laurent.

## Problèmes détectés et corrections
Aucune clé réelle détectée au scan du 17/12/2026 (seuls des exemples fictifs de format sk- dans les placeholders, le cas échéant). Aucune correction de code faite : copie telle quelle selon la règle de Mahamat.


## À quoi ça peut servir dans ton outil autonome
Brique agents / chat llm / orchestration de l'outil autonome.
