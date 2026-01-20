## Assemblage du génome 

La première étape de cette analyse est l'assemblage du génome à partir de reads longs. L'outil Canu est dédié a l'assemblage de reads longs (PacBio/Nanopore) et fonctionne en trois phases; la réduction des erreurs de séquençage, le suppression des régions de faible qualité et l'assemblage basé sur le chevauchement des reads. Canu utilise les reads PacBio non manipulé pour produire un fichier fasta du génome assemblé.

### Questions

### Interpretation

## Évaluation de l’assemblage 

La deuxième étape est l'évaluation de la qualité de l'assemblage faite avec l'outil QUAST qui calcul des paramètres comme N50,L50 et le nombre de contigs, compare l’assemblage au génome de référence et détecte les mesassamblages. Quast utilise les paramètres suivants:
-o quast_output → répertoire de sortie contenant les rapports
-r sequence_refde_E747.fasta → génome de référence (NCBI CP003583.1)
E745.fasta → génome assemblé à évaluer

### Commande 

(quast_env) maevasama@MacBook-Air-de-Maeva genome % quast -o quast_output -r /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/genome/sequence_refde_E747.fasta /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/genome/E745.fasta 

### Questions

### Interpretation


## Annotation 

La troisième étape de cette analyse est l'annotation du génome, réalisée avec Prokka qui identifie les gènes codants (CDS), les ARNr, ARNt, tmRNA et assignes des fonction en comparant les séquences a des bases de données. Prokka utilise les paramètres suivants:
E745.fasta→ génome assemblé en entrée
--outdir prokka_output→ dossier de sortie
--prefix E747_annote_prokka→ préfixe commun aux fichiers générés


### Commande

(prokka_env) maevasama@MacBook-Air-de-Maeva genome % prokka /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/genome/E745.fasta --outdir prokka_output --prefix E747_annote_prokka 

### Questions

### Interpretation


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

### Interpretation

## Alignement

La cinquième étape est celle de l'alignement des reads et est réalisée avec deux outils BWA et SAMtools. BWA aligne les reads RNA-seq sur le génome de référence et SAMtools convertit trie et indexe les alignements.
bwa : E745.fasta→ génome de référence
ERRXX_R1_paired.fq.gz / ERRXX_R2_paired.fq.gz → reads paired-end nettoyés
samtools :  ERRXX_sorted → préfixe du fichier BAM trié généré

### Commande 

bwa index ../genome/E745.fasta 

(base) maevasama@MacBook-Air-de-Maeva raw_data % mkdir -p /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/6.Mapping_results; for id in 69 70 71 72 73 74; do echo "--- Mapping ERR${id} en cours ---"; bwa mem -t 8 /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/genome/E745.fasta /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/3.trimmed/ERR${id}_R1_paired.fq.gz /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/3.trimmed/ERR${id}_R2_paired.fq.gz | samtools view -Sb - | samtools sort - /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/6.Mapping_results/ERR${id}_sorted; samtools index /Users/maevasama/Documents/E-sante/Bioinfo/Projet/data/raw_data/6.Mapping_results/ERR${id}_sorted.bam; done 

### Questions

### Interpretation


## Analyse de l’expression différentielle 

Enfin la dernière étapes de cette analyse consiste a faire le comptage et l'analyse de l'expression différentielle. Pour cela plusieurs outils sont utilisés, HTSeq pour le comptage , DESeq2 pour l'analyse de l'expression différentielle et MAplot,volcano plot et Heatmap pour la visualisation. 
HTseq : -i locus_tag → identifiant unique du gène utilisé
ERRXX_sorted.bam → alignements RNA-seq
E747_clean.gff  → annotation génomique nettoyée
DESseq2 : PARAMETRES
Ma plot:
volacano plot :
heatmap :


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

### Interpretation