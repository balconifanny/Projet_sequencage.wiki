## Assemblage du génome 

La première étape de cette analyse est l'assemblage du génome à partir de reads longs. L'outil Canu est dédié a l'assemblage de reads longs (PacBio/Nanopore) et fonctionne en trois phases; la réduction des erreurs de séquençage, le suppression des régions de faible qualité et l'assemblage basé sur le chevauchement des reads. Canu utilise les reads PacBio non manipulé pour produire un fichier fasta du génome assemblé.

### Questions

#### Quelle est la taille du génome ? 

3 168 410 pb 

#### Rapportez, à partir de l’article, les numéros d’accession des séquences déposées. 

Sur NCBI le numéro d’accession (CP003583.1) 

#### Combien de contigs attendez-vous ? Combien en obtenez-vous réellement ? 

On s’attend à un contig par chromosome et un contig par plasmide. On obtient 7 contigs. 

#### Quelle est la différence entre un « contig » et un « unitig » ? 

Un untig est une unité continue qui ne comporte pas de zones avec plusieurs possibilité elle représente souvent les région tres conservées. Un contig en revanche est composé de plusieurs unitig avec des zones moins conservées ou il y a plusieurs possibilités. 

#### Quelle est la différence entre un « contig » et un « scaffold » ? 

Un contig est une unité continue de zones plus ou moins conservées tandis qu’un scaffold est un assemblage de contig discontinu avec des zones totalement inconnues. 

#### Que sont les k-mers ? 

Les K-mers sont des peites séquences de k bases extraites de reads et permettent de detecter le chevauchement des reads et construire des graphiques d’assemblage. 

 
#### Quel(s) k-mer(s) devriez-vous utiliser ? 

 
#### Quels sont les problèmes et les avantages du choix d’un petit k-mer ? 
Et d’un grand k-mer ? 

Les petits k-mers permettent de trouver plus facilement des connections entre les reads et de faire face aux erreurs mais sont présents plusieurs fois dans le génome et peuvent être placer au mauvais endroit surtout dans les régions répétées. Les grands k-mers sont plus spécifiques et permettent d’assembler les régions répétées et de faire moins d’erreurs. 

Les petits k-mers sont donc plus adaptées a des données imparfaites car ils permettent de compenser les erreurs tandis que les grands k mers sont plus adaptés a des données de bonne qualité et permettent un meilleur résultat. 

#### Certains assembleurs incluent une étape de correction des reads avant l’assemblage. En quoi consiste cette étape ? 

Cette étape permet de corriger les erreurs de séquençage en choisissant la base la plus fréquente ce qui reduit le nombre de contigs et améliore la qualité globale de l’assemblage. 

## Évaluation de l’assemblage 

La deuxième étape est l'évaluation de la qualité de l'assemblage faite avec l'outil QUAST qui calcul des paramètres comme N50,L50 et le nombre de contigs, compare l’assemblage au génome de référence et détecte les mesassamblages. Quast utilise les paramètres suivants:
-o quast_output → répertoire de sortie contenant les rapports
-r sequence_refde_E747.fasta → génome de référence (NCBI CP003583.1)
E745.fasta → génome assemblé à évaluer

### Commande 

(quast_env) maevasama@MacBook-Air-de-Maeva genome % quast -o quast_output -r /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/genome/sequence_refde_E747.fasta /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/genome/E745.fasta 

### Questions

#### Que signifient des mesures comme N50, N90, etc. ?  
 
Ces mesures sont des indicateurs pour évaluer la continuité d’un assemblage génomique. Elles permettent de voir si le génome a été reconstruit en quelques gros morceaux ou s’il est fragmenté en plusieurs petites séquences. 
N50 correspond à 50% de l’assemblage qui est dans les contigs. Plus il est grand, mieux c’est. 
L50 correspond au nombre de contigs nécessaire pour atteindre 50% du génome. Plus c’est faible mieux c’est. 
N90 indique la qualité de 90% de l’assemblage. 
 
#### Comment peuvent-elles vous aider à évaluer la qualité de votre assemblage ? 
 
Un N50 élevé signifie que la moitié du génome est contenue dans de très grands fragments. Notre N50 est de 2 765 010 bp. Comme la longueur totale est de 3 168 410 bp, cela signifie qu’un seul fragment contient plus de la moitié des données. Quand le N90 est élevé, cela signifie que même les parties moins bien assemblées sont stockée dans des fragments exploitables. Notre N90 est de 223688 bp. Cela montre que 90% du génome est stockée dans des morceaux de 223 bp. Un L50 se doit d’être faible car cela indique un meilleur assemblage. Le nôtre est à 1 ce qui nous montre que le plus grand contig représente à lui seul la moitié du génome. 
 
 
#### Quelle mesure est la plus pertinente pour résumer la qualité de l’assemblage (N50, nombre d’ORF, complétude, taille totale, plus long contig, etc.) 
 
Les mesures les plus importantes pour résumé la qualité sont : 
Le N50 car il résume en valeur la taille des morceaux de notre assemblage 
Mésassemblages : Nous étudions ce paramètre aussi car le N50 ne suffit pas. Le N50 dévoile la longueur physique des morceaux sas vérifier s’ils sont corrects. Notre rapport indique 86 mésassemblages, cela signifie que nos longs contigs contiennent des erreurs de structure. 
La fraction du génome : sert à vérifier quel pourcentage du génome a été retrouvé dans les contigs. D’après notre assemblage, une fraction de 92% signifie qu’une grande majorité de la référence a été retrouvé. Cependant, il manque environ 7% de la séquence de référence 
 
 
#### Comment votre assemblage se compare-t-il à l’assemblage de référence ? Qu’est-ce qui a pu causer les différences ? 
 
De plus, quand nous regardons la longueur non alignée, nous voyons que 562 373 bp de l’assemblage ne correspond pas à la référence, on peut supposer qu’il s’agit de plasmide ou d’une contamination. Dans l’étude d’une bactérie, la souche peut posséder des plasmides que le génome de référence n’a pas. Cela expliquerait pourquoi la longueur totale de l’assemblage est plus grande que celle de la référence. + distance évolutive 
 
 
#### Pourquoi pensez-vous que votre assemblage est meilleur / moins bon que celui disponible publiquement ?  
 
 Pour déterminer si notre assemblage est meilleur ou pas comparé à la référence, il faudrait se focaliser sur la continuité et les divergences structurelles. 
 
Notre assemblage pourrait être considéré comme meilleur car avec 7 contigs et un L50 de 1, notre assemblage est solide. Notre plus grand fragment mesure 2 765 010 bp ce qui est plus long que la référence publique (2 698 137). Cela suggère que l’on a obtenu la reconstitution du génome en un seul bloc. La différence de pair de base entre les 2 fichiers peut être expliqué par le fait qu’il peut s’agir de contenu additionnel tel que des plasmides.  
 
Néanmoins, nous remarquons une instabilité structurelle visible pas des mésassemblages et une incomplétude par rapport à la référence (l’assemblage ne couvre que 92% de la référence publique.  
 
En conclusion, notre assemblage est meilleur pour découvrir de nouveaux gènes spécifiques à la souche E745 mais il est moins bon pour servir d’exemple structurelle à cause du nombre élevé de mésassemblages par rapport au génome public. 





## Annotation 

La troisième étape de cette analyse est l'annotation du génome, réalisée avec Prokka qui identifie les gènes codants (CDS), les ARNr, ARNt, tmRNA et assignes des fonction en comparant les séquences a des bases de données. Prokka utilise les paramètres suivants:
E745.fasta→ génome assemblé en entrée
--outdir prokka_output→ dossier de sortie
--prefix E747_annote_prokka→ préfixe commun aux fichiers générés


### Commande

(prokka_env) maevasama@MacBook-Air-de-Maeva genome % prokka /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/genome/E745.fasta --outdir prokka_output --prefix E747_annote_prokka 

### Questions

 
#### Quelles informations peut-on trouver dans le fichier de résumé (summary) de Prokka ?  
On retrouve 

l’organisme: identifiant de la souche, 
le nombre de contigs: nombre total des sequences traitées,  
le nombre de bases: longueur totale du génome en paires de bases,  
le nombre de CDS, de rRNA, tRNA, tmRNA: nombre d’éléments codants et d’ARN structuraux détectés 
#### Combien de gènes ont été prédits ?  
Le nombre de genes prédit correspond à la somme de tous les éléments annotés (CDS, rRNA, tRNA, tmRNA), il est de 3182. 

Quel est le nombre d’ARNr, d’ARNt, de séquences codantes (CDS) et de pseudogènes prédits ? 
rRNA : 18 
tRNA : 70 
Séquences codantes (CDS) : 3093 
Pseudogènes predicted : 0 
#### Qu’inférez-vous de la présence de pseudogènes dans le fichier de résumé, s’il y en a 
Il n’y a aucun pseudogenes rapporté dans le fichier. Cela signifie que Prokka n’a pas détecté de codons stops ou des décalages de cadre de lecture. L’absence de pseudogenes est un indicateur de la precision du séquençage et de notre assemblage car cela signifie qu’il y a peu d’erreurs de types insertions/délétions. 

 

#### Êtes-vous satisfait(e) de l’annotation ? 
Oui, cette annotation est satisfaisante car on a une cohérence de la densité génique : on a environ 3100 CDS pour un génome de 3,1 Mb. On a un gène par kilobase ce qui semble être la norme pour les procaryotes. 


## Traitement des reads

L'étape suivante est le contrôle de la qualité et le prétraitement de l'ARN-seq. Pour cette étape plusieurs outils sont utilisés; FastQC, MultiQC et Trimmomatic. FastQC analyse la qualité des reads avec des indicateurs comme le score phred le contenu en GC ou l présence d'adaptateurs. PARAMETRES
MultiQC permet de regrouper tous les rapports FastQC dans un seul document.
Trimmomatic permet lui d’enlever les adaptateurs, les bases de mauvaises qualité et les reads trop courts
les paramètres de trimmomatic sont les suivants :
PE : données paired-end
ILLUMINACLIP : suppression des adaptateurs
LEADING / TRAILING : coupe bases de mauvaise qualité
SLIDINGWINDOW : trimming dynamique
MINLEN : longueur minimale des reads

### Commande 

(base) maevasama@MacBook-Air-de-Maeva prokka_output % fastqc /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797969.subsampled_1.fastq.gz /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797969.subsampled_2.fastq.gz /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797970.subsampled_1.fastq.gz /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797970.subsampled_2.fastq.gz /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797971.subsampled_1.fastq.gz /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797971.subsampled_2.fastq.gz /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797972.subsampled_1.fastq.gz /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797972.subsampled_2.fastq.gz /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797973.subsampled_1.fastq.gz /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797973.subsampled_2.fastq.gz /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797974.subsampled_1.fastq.gz /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797974.subsampled_2.fastq.gz 
 
 
(base) maevasama@MacBook-Air-de-Maeva multiqc % multiqc /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797969.subsampled_1_fastqc.zip /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797969.subsampled_2_fastqc.zip /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797970.subsampled_1_fastqc.zip /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797970.subsampled_2_fastqc.zip /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797971.subsampled_1_fastqc.zip /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797971.subsampled_2_fastqc.zip /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797972.subsampled_1_fastqc.zip /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797972.subsampled_2_fastqc.zip /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797973.subsampled_1_fastqc.zip /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797973.subsampled_2_fastqc.zip /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797974.subsampled_1_fastqc.zip /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/0.Raw-data/ERR1797974.subsampled_2_fastqc.zip 

Pour télécharger le fichier adaptateurs:  

curl -L -O https://raw.githubusercontent.com/usadellab/Trimmomatic/main/adapters/TruSeq3-PE.fa 
 
Boucle:  
for id in 69 70 71 72 73 74; do echo "-------------------------------------------------------" echo "Traitement de l'échantillon : ERR17979${id}" echo "-------------------------------------------------------" trimmomatic PE -threads 8 \ 0.Raw-data/ERR17979${id}.subsampled_1.fastq.gz \ 0.Raw-data/ERR17979${id}.subsampled_2.fastq.gz \ trimmed/ERR${id}_R1_paired.fq.gz trimmed/ERR${id}_R1_unpaired.fq.gz \ trimmed/ERR${id}_R2_paired.fq.gz trimmed/ERR${id}_R2_unpaired.fq.gz \ ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:50 done 

Fastqc /multiqc apres trim> controle qualité : 
fastqc trimmed/*_paired.fq.gz -o trimmed/ 
 
multiqc fastqc_aptrim/ -o multiqc_aptrim/ 

### Questions

#### FastQC 

#### Quelle est la structure d’un fichier FASTQ ? 
 
Un fichier fastqc est structuréde cette manière : 
Ligne 1 : @ , suivi de l’identifiant  
Ligne 2 : séquence brute de nucleotides (A,T,C,G) 
Ligne 3 : ommence par + qui sert de séparateur 
Ligne 4 : chaine de caractère codant le score de qualité pour chaque base de la ligne 2 
 
#### Quelle est la qualité des données stockées dans les fichiers FASTQ ? 
 
La qualité des données est stockée sous forme de scores phred. 
 
#### Comment les lectures appariées sont-elles identifiées ? 
 
Les lectures issues d’un séquençage paired-end sont séparées dans 2 fichiers, par exemple E747_R1.fastq et E747_R2.fastq 
 
#### Quelle est la qualité de vos données ? 
 
La qualité globale des données est excellente, pour la majorité des modules : 
Basic statistiques 
Per base sequence quality : La quasi-totalité de la lecture se situe dans la zone verte, avec des scores Phred médians supérieurs à 34 tout au long des 150 bp. 
Per sequence quality scores : Le pic de distribution de la qualité par séquence est centré sur un score de 38, ce qui est très élevé. 
Contenu en N : Il n'y a pratiquement aucune base indéterminée (N) détectée dans les séquences. 
Sequence length distribution 
 
 
#### Qu’est-ce qui peut générer les problèmes observés dans vos données ? Ceux-ci peuvent-ils poser des problèmes lors des analyses ultérieures ? 
 
 
Bien que la qualité soit globalement très bonne, des alertes (Warnings) sont visibles dans le rapport : 
A. Per base sequence content (Warning) : 
Observations : On observe une instabilité des proportions de bases (A, C, G, T) tout au long de la lecture  
Origine : C'est un biais classique lié à l'utilisation d'amorces aléatoires (random hexamers) lors de la préparation de la librairie Illumina. Ces amorces ne se fixent pas de manière parfaitement aléatoire, créant un léger déséquilibre au début du séquençage. 
Impact : Ce biais n'est généralement pas problématique pour un assemblage de novo ou un alignement, car il ne reflète pas une mauvaise lecture mais un biais de distribution. 
B. Per sequence GC content 
C. Sequence Duplication Levels (Warning) : 
Observations : Le rapport indique un taux de séquences dupliquées légèrement supérieur aux attentes pour un génome de cette taille. 
Origine : Cela peut être dû à une sur-amplification par PCR lors de la préparation de la librairie ou à une couverture très profonde de certaines zones génomiques (comme les gènes d'ARN ribosomaux ou les plasmides). 
Impact : Un taux de duplication élevé peut entraîner une estimation faussée de la fréquence de certains variants ou une complexité inutile du graphe d'assemblage. Cependant, pour un assemblage bactérien comme E. faecium, cela aide souvent à couvrir les zones difficiles. 
D. Overreprensented sequences 
E. Adaptater content 

#### Trimmomatic 

#### Combien de reads ont été éliminées après le trimming ? 
 
Tous les fichiers unpaired ne sont pas utile. Ils contiennent les lectures qui ont survécu au nettoyage, mais dont le partenaire (l'autre côté de la paire) a été supprimé car il était de trop mauvaise qualité ou trop court. 
 
#### Comment cela peut-il affecter vos analyses et résultats futurs ? 
 
Pour notre assemblage (qui a donné seulement 7 contigs), nous allons principalement utilisé les fichiers paired. 
 
#### Quelle est la qualité de vos données après le trimming ? 
 
Contamination d'adaptateurs : Le trimming a considérablement réduit la présence d'adaptateurs 
Échantillons exclus : Aucun échantillon n'a été exclu. Les 12 fichiers "paired" indiquent que nos échantillons originaux ont tous fourni assez de données de qualité. 
 
 
#### Que font les options LEADING, TRAILING et SLIDINGWINDOW ? 
 
LEADING : Coupe les bases au tout début de la lecture si leur qualité est inférieure au seuil. Cela élimine les erreurs d'amorçage. 
TRAILING : Coupe les bases à la toute fin de la lecture si elles sont de mauvaise qualité. C'est essentiel car la qualité Illumina chute souvent en fin de lecture. 
SLIDINGWINDOW : Elle scanne la lecture avec une fenêtre (ex: 4 bases) et coupe tout le reste de la lecture dès que la qualité moyenne de la fenêtre tombe sous un seuil 

#### La majorité des échantillons se situent-ils désormais dans des plages de qualité acceptables ? 

Oui car d'après nos rapports FastQC (ERR69 à ERR73), la quasi-totalité des indicateurs critiques sont passée au vert (PASS).  

 
Réponses aux questions avec le fichier mutiqc.  
 

#### Le trimming a-t-il permis d’améliorer la qualité des données pour la plupart des échantillons ? 

Oui, de façon significative oui car le trimming a agi comme un "filtre de pureté" :en supprimant les bases de mauvaise qualité en fin de lecture (via TRAILING). 
 
#### Faut-il éliminer certaines lectures (reads) en fonction de leur longueur ou de leur qualité après trimming ? 

Non, ce n'est plus nécessaire car les lectures de trop faible qualité ont déjà été écartées par Trimmomatic (elles se trouvent dans les fichiers "unpaired"). 
 
#### Le trimming a-t-il amélioré les scores de qualité par base ? 
Non. Avant le trimming, on observe souvent une hausse  de la qualité autour de 37/38% de score Phred. Après Trimmomatic, le graphique "Per sequence quality scores" montrent toujours un scrore Phred moyen d’environ 37%. La qualité reste dans la zone verte jusqu'à la fin.  
 
#### La contamination par les adaptateurs a-t-elle été significativement réduite ? 

Oui, elle a été quasiment éliminée. Le graphique "Adapter Content" de MultiQC affiche désormais un statut PASS (vert) pour tous les échantillons. C'est une étape cruciale car sans cela, les séquences d'adaptateurs auraient pu être confondues avec de l'ADN bactérien. 
#### Avez-vous exclu certains échantillons ? Expliquez. 

Non, aucun échantillon n'a été exclu. Les 6 réplicas (ERR69 à ERR74) ont tous survécu au nettoyage avec des statistiques très homogènes. Cela signifie que même après un nettoyage, chaque échantillon a conservé une quantité suffisante de lectures appariées ("paired") pour être exploitable. 


## Alignement

La cinquième étape est celle de l'alignement des reads et est réalisée avec deux outils BWA et SAMtools. BWA aligne les reads RNA-seq sur le génome de référence et SAMtools convertit trie et indexe les alignements.
bwa : E745.fasta→ génome de référence
ERRXX_R1_paired.fq.gz / ERRXX_R2_paired.fq.gz → reads paired-end nettoyés
samtools :  ERRXX_sorted → préfixe du fichier BAM trié généré

### Commande 

bwa index ../genome/E745.fasta 

(base) maevasama@MacBook-Air-de-Maeva raw_data % mkdir -p /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/6.Mapping_results; for id in 69 70 71 72 73 74; do echo "--- Mapping ERR${id} en cours ---"; bwa mem -t 8 /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/genome/E745.fasta /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/3.trimmed/ERR${id}_R1_paired.fq.gz /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/3.trimmed/ERR${id}_R2_paired.fq.gz | samtools view -Sb - | samtools sort - /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/6.Mapping_results/ERR${id}_sorted; samtools index /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/6.Mapping_results/ERR${id}_sorted.bam; done 

### Questions

#### Quel pourcentage de vos lectures (reads) s’alignent sur vos contigs ? Pourquoi pensez-vous que c’est le cas ? 

 

#### Quels problèmes potentiels peuvent empêcher des reads d’ARNm de s’aligner correctement sur les gènes du chromosome ? 

Plusieurs facteurs peuvent empêcher l’alignement : 

La contamination par l’ADN génomique 
Les erreurs de séquençage : mismatchs trop nombreuses peuvent empêcher l’aligneur de reconnaitre le gène 
Régions répétées : les gènes d’ARNm peuvent se ressembler et un read d’ARNm ne peut pas savoir sur quel gène identique s’aligner 
 
#### Vous attendez-vous à ce que cela soit différent entre des projets procaryotes et eucaryotes ? 

Oui, la différence entre eucaryotes et procaryotes : 

Eucaryotes : les gènes contiennent des introns (zones non codantes) alors que l’ARNm mature ne contient que des exons. Il faudra donc un aligneur spécifique pour réaliser l’alignement. 
Procaryotes : les gènes ne contiennent que des exons. Donc l’ARNm est la copie exacte de l’ADN du gène. L’alignement est plus simple et direct. 
#### Quel pourcentage de reads s’alignent sur des gènes ? 

Pour l’ADN -seq : 85 à 90% des reads s’alignent sur les gènes. L’annotation prokka nous montre que 3093 CDS pour 3,1 Mb : ce qui confirme que la majorité de l’ADN code pour des protéines. 
#### Combien de reads ne s’alignent pas sur des gènes ? Que signifie cela ? 

 

 
#### Comment cela est-il lié au type de données de séquençage que vous analysez ? 

Si nous analisons de l’ADN-seq (génomique) : on s’attend à une couverture uniforme sur tout le génome. 

Si nous analisons de l’ARN-seq (transcriptomique) : on ne voit des reads que à l’endroit où les gènes sont exprimés. 

#### Que déduisez-vous des différences de couverture des reads le long du génome ? 

En observant les fichiers BAM et QUAST, on peut déduire que : 
Les pics de couverture peuvent indiquer des éléments multi-copies comme des plasmides (souvent très abondants) ou des gènes répétés (ARNr). 
Les creux de couverture : Zones riches en GC ou séquences "toxiques" qui se séquencent mal. 
 

#### Observez-vous de grandes différences entre les réplicats ? 

Les réplicats présentent une homogénéité remarquable après le nettoyage effectué par Trimmomatic. Leurs profils de qualité sont quasi identiques, avec des scores Phred médians élevés montrant une précision de lecture optimale. La signature génomique est constante, le taux de GC restant stable entre  37 et 38 %. Les biais observés, comme le déséquilibre des bases en début de séquence, sont systématiques et partagés par tous. 


## Analyse de l’expression différentielle 

Enfin la dernière étapes de cette analyse consiste a faire le comptage et l'analyse de l'expression différentielle. Pour cela plusieurs outils sont utilisés, HTSeq pour le comptage , DESeq2 pour l'analyse de l'expression différentielle et MAplot,volcano plot et Heatmap pour la visualisation. 
HTseq : -i locus_tag → identifiant unique du gène utilisé
ERRXX_sorted.bam → alignements RNA-seq
E747_clean.gff  → annotation génomique nettoyée
DESseq2 : object → DESeqDataSet à analyser 
test → choix du test statistique


### Commande 

conda create -n env_htseq python=3.12 -y 
conda activate env_htseq 
conda install -c bioconda htseq -y 
 
Nous allons créer une version "propre" du fichier GFF qui ne contient que les annotations, pour que HTSeq ne soit pas perturbé. 

Fichier gff :
sed '/^##FASTA/,$d' /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/genome/prokka_output/E747_annote_prokka.gff > /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/genome/prokka_output/E747_clean.gff 
comptage: for bam in *_sorted.bam; do echo "Comptage en cours pour $bam..." htseq-count -f bam -r pos -s no -t CDS -i locus_tag \ $bam /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/genome/prokka_output/E747_clean.gff > ${bam%.bam}_counts.txt done 

DEseq2 :
conda create -n env_deseq2 r-base=4.4 bioconductor-deseq2 r-ggplot2 r-pheatmap r-essentials -y 
 
library(DESeq2) 
dir <- "/Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/6.Mapping_results" 
files <- c("ERR69_sorted_counts.txt", "ERR70_sorted_counts.txt", "ERR71_sorted_counts.txt",  
           "ERR72_sorted_counts.txt", "ERR73_sorted_counts.txt", "ERR74_sorted_counts.txt") 
names <- c("Temoin1", "Temoin2", "Temoin3", "Serum1", "Serum2", "Serum3") 
conds <- c("Temoin", "Temoin", "Temoin", "Serum", "Serum", "Serum") 
sampleTable <- data.frame(sampleName = names, fileName = files, condition = conds) 
dds <- DESeqDataSetFromHTSeqCount(sampleTable = sampleTable, directory = dir, design = ~ condition) 
dds$condition <- relevel(dds$condition, ref = "Temoin") 
dds <- DESeq(dds) 
res <- results(dds) 
summary(res) 
head(res) 

Maplot :
pdf("/Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/MAPlot_E747.pdf") 
plotMA(res, main="MA-Plot: Serum vs Temoin (E. faecium)", ylim=c(-5,5)) 
dev.off() 

Volcanoplot :
pdf("/Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/VolcanoPlot_Final.pdf", width=8, height=8) 
colors <- ifelse(res$padj < 0.05 & abs(res$log2FoldChange) > 1, "red", "black") 
plot(res$log2FoldChange, -log10(res$padj),  
     pch=20,  
     main="Volcano Plot: E. faecium (Serum vs Témoin)", 
     xlab="Log2 Fold Change (Force du changement)",  
     ylab="-log10 Adjusted P-value (Significativité)", 
     col=colors) 
abline(h=-log10(0.05), col="blue", lty=2) # Seuil p-value < 0.05 
abline(v=c(-1, 1), col="gray", lty=2)     # Seuil changement x2 
dev.off() 

Heatmap:
library(pheatmap) 
top30_idx <- head(order(res$padj), 30) 
matrix_data <- log2(counts(dds, normalized=TRUE)[top30_idx, ] + 1) 
matrix_data <- matrix_data[complete.cases(matrix_data), ] 
pdf("/Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/Heatmap_PROPRE.pdf", width=12, height=10) 
pheatmap(matrix_data,  
         cluster_rows=TRUE,  
         cluster_cols=TRUE,  
         annotation_col=data.frame(Condition=conds, row.names=names), 
         fontsize_row=8, 
         main="Expression des 30 gènes les plus significatifs") 
dev.off() 

Recherche des gènes "Stars"

grep -E "00055|00626|00054|02337|00077" /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/genome/prokka_output/E747_annote_prokka.gff | grep "product=" | cut -f 9 | cut -d ';' -f 1,5 

### Questions

#### Si vos résultats d’expression diffèrent de ceux de l’article publié, quelles pourraient en être les raisons ? 

Si les résultats d’expression diffèrent de la publication, les raisons peuvent être multiples: 

Notre assemblage (3,1Mb) est plus grand que la reference standard (2,7 Mb). On a surement annoté des genes en plus qui n’ont pas été pris en compte dans l’article. 
On a utilisé plusieurs logiciels pour l’alignement ( BWA et Samtools), ce qui a pu modifier les résultats. 
#### Comment les différents échantillons et réplicats se regroupent-ils (clustering) entre eux ? 

En observant la Heatmap : 

Nous voyons que les échantillons se regroupent par conditions. Les 3 réplicas du témoin (1,2,3) sont côte à côte et présentent un profil d’expression similaire (blocs de couleurs homogènes). On peut constater la même chose pour les réplicas du sérum. Une variabilité est visible entre les conditions (témoins vs sérum) et non entre les réplicas. Cela valide la robustesse de notre expérience. 

 

#### Quel est l’effet du choix du seuil de p-value sur les résultats d’expression ? 

L’effet du choix du seuil est important parce que un seuil grand augmente le risque de faux positifs . Dans notre étude, un seuil plus sévère ( 0,01 au lieu de 0,05) diminue le nombre de genes significatifs. Sur notre Volcano plot, on a des genes avec une significativité jusqu’à 10 puissance -200 ce qui permet d’être très sélectif. 

 
#### Quelles en sont les implications ? 

Un seuil élevé augmente le risque de faux positifs ( genes identifiées par erreur.  

#### Qu’est-ce que la q-value et en quoi diffère-t-elle de la p-value ? 

La p-value c’est la probabilité qu’un gene apparaisse different par hazard pour un test unique. 

La q-value c’est la p-value corrigée pour des tests multiples. 

 
#### Laquelle devez-vous utiliser pour déterminer si un résultat est statistiquement significatif ? 

Pour déterminer si un résultat est statistiquement significatif, On pourrait utiliser la q-value car il couvre plusieurs tests et c’est la p-value corrigée. 

#### Une étape de normalisation est-elle nécessaire ? 

Oui elle est nécessaire pour comparer les échantillons.  

 
#### Par rapport à quoi normaliseriez-vous les données ? 

On normalise les données par rapport au nombre total de reads et à la composition de l’ARN.  

 
#### DESeq réalise-t-il cette normalisation ? 

DESeq réalise une normalization pour corriger les biais de taille de la librairie. 

#### Que feriez-vous pour augmenter la puissance statistique de votre analyse d’expression ? 

Pour augmenter la puissance de notre analyse, on pourrait: 

Augmenter le nombre de réplicas 
Augmenter le nombre de reads par échantillon 
#### Dans le projet de métagénomique, les données n’offrent pas une puissance statistique suffisante pour une analyse d’expression différentielle. Pourquoi ? 

En métagénomique, le séquençage est fait entre un mélange d’espèces. La qualité des reads pour une espèce precise est souvent faible entre les échantillons pour permettre un test statistique suffisant pour une analyse d’expression différentielle. 

 
#### Que peut-on néanmoins apprendre à partir de ces données ? 

On peut néanmoins apprendre la composition taxonomique, les genes presents, même si on peut pas affirmer leur niveau d’actiité précis.  
 
