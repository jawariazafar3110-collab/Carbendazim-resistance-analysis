# Carbendazim-resistance-analysis
Beta-tubulin gene and protein analysis for carbendazim resistance
##Aim:
To check carbendazim resistance in beta -tubulin gene and protein
##Sequences used:
Botrytis cinerea beta -tubulin gene
Botryotinia fuckeliana beta -tubulin gene
Note:Both are the name of same fungi.
##Tools Used:
NCBI
EMBOSS NEEDLE
EMBOSS WATER
##RESULTS:
### Step 1: DNA Alignment with EMBOSS Needle
First, we took the beta-tubulin DNA sequences of Botrytis cinerea and Botryotinia fuckeliana from NCBI and aligned them using EMBOSS Needle. Needle does global alignment, so it tried to align the full sequences from start to end. Because the DNA sequences were long, the alignment gave many gaps and the result was not clear.

### Step 2: DNA Alignment with EMBOSS Water
To solve this problem, we aligned the same DNA sequences using EMBOSS Water. Water does local alignment, so it aligned the best matching region of the sequences. This time the result was clear. The aligned length was 1767, the identity was 1759/1767 (99.5%), the similarity was 1759/1767 (99.5%), and there were only 2 gaps (0.1%). This showed that only 8 nucleotides were different between the two DNA sequences.But through this we could not find the reason of resistance against carbendazim .

### Step 3: Protein Alignment with EMBOSS Needle
After the DNA result, we checked the same gene at the protein level. We took the protein sequences and aligned them using EMBOSS Needle. The aligned length was 447, the identity was 446/447 (99.8%), the similarity was 447/447 (100.0%), and there were 0 gaps. This showed that only 1 amino acid was different, and that amino acid was also similar.

### Conclusion
Our results show that the two sequences are almost identical at both the DNA level (99.5% identity) and the protein level (99.8% identity, 100.0% similarity). This supports that Botrytis cinerea and Botryotinia fuckeliana are two names of the same fungus

