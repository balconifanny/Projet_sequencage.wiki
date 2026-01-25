## Evaluation de l'assemblage 

L’outil quast nous a généré plusieurs fichiers tel que report.htlm. A travers ce fichier, nous observons le rapport de l’évaluation du génome. Il compare les séquences d’ADN au génome de référence. Concernant la qualité de l‘assemblage, nous voyons qu’il y a la présence de 7 contigs au total, c’est le signe d’une bonne continuité car plus le nombre de contigs est faible, mieux l’assemblage est. Le plus grand contig mesure 2 765 010 mégabases ce qui représente environ la moitié du génome.  

Nous regardons aussi le paramètre N50 qui est une mesure statistique de la longueur des contigs. Dans notre cas, la moitié de l’assemblage est contenue dans des morceaux de 2 765 010 mégabases. Nous regardons aussi le L50 où 1 seul contig suffit à couvrir 50% de la taille du génome.  
Maintenant comparons avec la référence. Le fichier de référence a été trouvé sur NCBI avec le numéro d’accession CP003583.1. La longueur de l’assemblage fait 3 168 410 bp alors que la longueur de la référence fait 2 698 137 bp. Cela montre que l’assemblage est plus long que la référence. Aussi, nous observons à travers ce fichier (report.html) que la fraction du génome est de 92%. Ceci nous indique que l’assemblage ne couvre que 92% de la référence. C’est bien mais pas assez, il manque environ 8% de la référence. De plus, quand nous regardons la longueur non alignée, nous voyons que 562 373 bp de l’assemblage ne correspond pas à la référence, on peut supposer qu’il s’agit de plasmide ou d’une contamination. Dans l’étude d’une bactérie, la souche peut posséder des plasmides que le génome de référence n’a pas. Cela expliquerait pourquoi la longueur totale de l’assemblage est plus grande que celle de la référence. 

Puis, quand regardons le taux de duplication, nous voyons qu’il est à 1,033. Ce chiffre est proche de 1 ce qui indique qu’il y a peu de séquences répétées par l’outil d’assemblage. Enfin, en regardant le contenu GC, nous voyons que le taux de GC de l’assemblage (37,7%) est proche de celui de la référence (38,15%), ce qui est un bon indicateur de cohérence biologique. 

Ensuite, focalisons-nous sur la précision et les erreurs. En regardant le mésassemblage, le rapport nous montre qu’ils sont au nombre de 86 : 82 relocations et 4 inversions. Le nombre est élevé, montrant que les séquences ont pu être mises bout à bout de manière incorrecte par rapport à la structure de référence. De plus, une longueur de l’assemblage ne correspond pas à la référence ce qui suggère la présence de plasmides ou d’impuretés. En observant le mismatches per 100 kb (taux d’erreur), nous voyons qu’il est nombre de 165,5. 
 
En somme, l’assemblage bon techniquement car il est long et il y a peu de contigs, cependant on remarque la présence de nombreux mésassemblages par rapport à la référence.  

## Traitement des reads

 Le rapport MultiQC montre que le séquençage est de bonne qualité. Les scores de fiabilité des bases sont excellents sur toute la longueur des lectures et il n'y a pas de pollution par des adaptateurs.

La séparation des échantillons en deux groupes correspond aux conditions de l’expérience. Le groupe présentant un profil standard correspond à la culture en milieu riche, tandis que le groupe affichant des alertes de qualité correspond à la culture en sérum humain. Ces alertes reflètent la difficulté de la réalité biologique : le sérum est un milieu de stress où la bactérie modifie son expression, et c'est une matrice complexe rendant l'extraction d'ARN difficile.

Le taux de duplication très élevé, dépassant 50%, est structurel et attendu. Il s'explique par la petite taille du génome bactérien, la réduction de la diversité des transcrits due au stress, et les cycles de PCR supplémentaires nécessaires pour compenser la faible quantité d'ARN dans le sérum.

Le biais de séquence observé sur les premières bases correspond aux amorces aléatoires utilisées.

En conclusion, les particularités observées valident la nature des échantillons décrite dans l'article. Les données sont cohérentes et exploitables pour l'analyse.


L'analyse du second rapport MultiQC, correspondant aux données après nettoyage, montre que le filtrage a été strict mais efficace. Le volume de données a été massivement réduit : environ 60% des lectures ont été éliminées. Cette réduction garantit que seules les séquences de haute fiabilité ont été conservées.

La qualité des données restantes est maintenant parfaite. Les séquences contaminantes et les adaptateurs ont totalement disparu. La longueur des lectures est restée quasiment  intacte à 100 paires de bases. Cela indique que le processus a privilégié la suppression des mauvaises lectures plutôt que de les raccourcir, pour préserver le maximum d'information pour l'alignement futur.

Les taux de duplication restent significatifs (entre 30 et 45%) malgré le nettoyage, et la distinction entre les groupes BHI et sérum est toujours visible. Cela confirme qu'on a retiré le les erreurs techniques sans effacer le signal biologique. Ce jeu de données est maintenant propre et prêt pour l’alignement sur le génome. 

## Analyse de l'expression différentielle 

### MAplot 

Les données sont symétriques par rapport au 0 donc elles sont bien normalisées. Il n'y a pas de changement d'expression majeur entre la condition témoin et sérum, il y a des gens surexprimés et d'autres sous exprimés. Le sérum a donc un rôle dans le changement d'expression de certains gènes. 

### Volcanoplot 

Les gènes significatifs sont représentés haut sur le graphique et loin du centre les gènes avec un fort changement. A gauche les gènes sous exprimés et à droite les gènes surexprimés. Il y a beaucoup de gènes significatifs et fort et très peu de gènes fort mais non significatifs. Le sérum induit une forte régulation de certains gènes significatifs. 

### Heatmap 

On remarque sur la Heatmap deux grands groupes, des gènes très exprimés dans la condition témoin et sous exprimés dans le sérum et des gènes peu exprimés dans la condition témoin et surexprimés dans le sérum.  Les clusters identifiés sont surement des gènes corégulés qui sont impliqué dans les mêmes voies biologiques au contact du sérum 

### Gènes stars identifiés  

Les gènes identifiés sont tuf_1 (facteur d’élongation) qui permet la synthèse protéique et deux gènes impliqués dans le métabolisme énergétique, fba (Fructose-bisphosphate aldolase)  enzyme importante de la glycolyse et OMENCOFM_00077 similaire à P16336 (Phosphoglycerate mutase). 

Les autres n’ont pas de gènes annotés (OMENCOFM_00054 et OMENCOFM_02337) donc pas de fonction connue mais peuvent être tout aussi important dans le métabolisme de la bactérie. 

### Conclusion expression différentielle  

Les graphiques permettent de montrer que le sérum induit un changement d'expression pour certains gènes qui sont alors surexprimés ou sous exprimés. Avec le volcanoplot on remarque que certains gènes sont significatifs et on un changement d'expression fort. Et avec la heatmap on peut identifier des clusters de gènes significatifs qui sont probablement corégulés. Les gènes impliqués dans la synthèse protéique et le métabolisme énergétique sont surexprimés lors du contact de la bactérie avec le sérum humain. 