# Tuberculose  

Arya, Rakesh et al. “Computational reassessment of RNA-seq data reveals key genes in active tuberculosis.” PloS one vol. 19,6 e0305582. 27 Jun. 2024, doi:10.1371/journal.pone.0305582 

### Problématique 

La tuberculose est l'une des principales causes de mortalité infectieuse dans le monde, et l'émergence de souches multirésistantes renforce le besoin d'identifier de nouveaux biomarqueurs. Les outils diagnostiques actuels sont rapides mais ciblent un nombre limité de gènes, ce qui limite leur portée. L'objectif de l'étude était donc de réanalyser des données RNA-seg issues du séquençage de nouvelle génération pour repérer des gènes clés associés à la tuberculose active, pouvant servir de cibles diagnostiques ou thérapeutiques. 

### Solution 

Pour y répondre, les auteurs ont utilisé deux jeux de données publics (GSB42826 et GSE42830) regroupant des profils de patients atteints de tuberculose active et de témoins sains. L'ensemble des données a été retraité afin d'identifier les gènes différentiellement exprimés. Au total, 62 gènes ont été retenus: 57 surexprimés et 7 sous-exprimés. Les analyses d'enrichissement ont montré que ces gènes étaient fortement associés aux voies immunitaires, en particulier celles dépendant de l'interféron. 

### Outils utilisés 

L'étude repose sur des technologies de séquençage de nouvelle génération. 

GEO2R a permis l'identification des gènes différentiellement exprimés. Les plateformes STRING et Metascape ont ensuite été utilisées pour construire un réseau d'interactions protéiques et analyser les fonctions biologiques associées. L'algorithme MCODE a isolé les modules de gènes les plus densément connectés. Enfin, la pertinence diagnostique des gènes identifiés a été évaluée par courbes ROC à partir d'un jeu de données indépendant, afin de confirmer leur robustesse. 

### Interprétation des données 

Le module principal obtenu par MCODE comprenait 18 gènes fortement interconnectés. Parmi eux. trois se démarquent par leurs performances lors de la validation : GBPS, IFTTM3 et EPSTIl. Les analyses montrent une très forte capacité discriminante pour distinguer les patients atteints de tuberculose active des individus sains. GBPS est le gène le plus performant avec une AUC de 0,986. 

L'association des trois marqueurs offre également une précision élevée avec une AUC de 0,958 et une sensibilité de 100 %. Les résultats restent cohérents à travers plusieurs ensembles de données, ce qui confirme la solidité des signatures identifiées. 

### Conclusion 

L'étude montre que l'exploitation de données NGS publiques est une stratégie efficace pour repérer des gènes d'intérêt liés à la tuberculose active. Cette approche est rapide, reproductible et beaucoup moins coûteuse que des analyses expérimentales. Les gènes GBP5, IFITM3 et EPSTIl apparaissent comme des biomarqueurs solides et pourraient renforcer les outils diagnostiques existants, voire ouvrir la voie à de nouvelles stratégies thérapeutiques. 

 
# Cancer du sein 

### Problématique
En ce qui concerne le cancer du sein aux États-Unis, il a été observé des disparités raciales persistantes. Bien que l’incidence du cancer soit plus faible chez les femmes noires, le taux de mortalité est plus élevé chez ces dernières que chez les femmes blanches. Ces écarts pourraient s’expliquer par des facteurs biologiques et d’accès aux soins, mais les données nationales intégrant la génomique restent limitées.

### Solution  
à travers cette étude, des solutions ont été apportées: 
par la comparaison des profils de bio marqueur, 
l’utilisation du séquençage de nouvelle génération NGS pour identifier des altération génétiques comme PK3CA ou ESR1 

### Outils utilisés
L’équipe de recherche à mobiliser plusieurs outils, telles que: 
l’utilisation des bases de données regroupant plus de 280 clinique d’oncologie aux États-Unis, 
les technologies de NGS avec des tests de profilage génomiques analysant plus de 300 gènes,
des modèles statistiques, tels que la méthode de Caplan, pour évaluer la survie 

### Interprétation des données 
L’analyse des 2384 patients révèle des différences majeures entre les patients noirs et les patients blancs. Donc les patientes noires sont diagnostiquées plus jeunes, mais présentent souvent des tumeurs à des stades beaucoup plus agressifs. Concernant le profilage génomique, la mutation PIK3CA est moins fréquente chez les patientes noires que chez les autres. Donc en première ligne, les patientes noires ont 38 % de chance en moins de recevoir des inhibiteurs de CDK 4/6. Elles sont donc plus souvent orientées vers la chimiothérapie. 

### Conclusion 
le NGS nous montre que les mutations PK3CA sont moins fréquentes chez un type de population plutôt que d’autres et malgré cette prévalence, le NSS est indispensable pour identifier le taux de patientes noires, pouvant bénéficier le thérapie ciblé. Un accès précoce et systématique au profil génomique est essentiel pour remplacer la chimiothérapie par la médecine de précision et réduire les disparités de survie. 
