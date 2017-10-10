# ConsHMM
ConsHMM parses data from Multiple Sequence Alignment (MAF) files into a format suitable for ChromHMM to learn a conservation state model.

## Step 1: Extracting sequence information from MAF files
MAF files are somewhat bulky in nature and contain a lot more information than required for the purpose of ConsHMM. `parseMAF.py` takes in a MAF file, and extracts just the sequence information into a csv file. The MAF files must encode an N-way multiple sequence alignment between a reference species s, and N-1 other species.

To perform this step on the MAF files encoding the 100-way multiple sequence alignment from UCSC, download the `chr*.maf` files from http://hgdownload.soe.ucsc.edu/goldenPath/hg19/multiz100way/maf. To parse any chromosome, replace chr22 in the following command with the chromosome of choice and hg19 with the genome name of the reference speciess in the alignment:

    python parseMAF.py chr22.maf.gz speciesUCSC100way.txt chr22_maf_sequence.csv.gz chr22 hg19 hg19.chrom.sizes

The `speciesUCSC100way.txt` is provided in this repository and contains the names of all the species in the 100-way alignment. The hg19 chromosome sizes were downloaded from [here](https://genome.ucsc.edu/goldenpath/help/hg19.chrom.sizes). You will need to provide analogous files for another multiple sequence alignment. The order of the species in the spcies file is not important. Due to the output file being quite large, `parseMAF.py` outputs directly into `.gz` format. Many alignments will be accompanied by a `.nh` file that contains the underlying phylogenetic tree. `extractSpeciesNames.py` can be used to parse one of these files into a list of species using a command such as below:

    python extractSpeciesNames.py hg19.100way.nh speciesUCSC100way.txt

However, the formatting and species naming in these .nh files is not well standardized, so you will want to check this output manually and make sure it contains the correct number and names of species.

## Step 2: Transforming sequence information files to binary files for ChromHMM
ChromHMM requires files to be in the binary format explained in the [ChromHMM Manual](http://compbio.mit.edu/ChromHMM/ChromHMM_manual.pdf). Because the conservation states are learned at base-wise resolution but genomes are too big, we will sample the genome for training data in the following step. binarizeAlignment.py converts the _maf_sequence.csv.gz files into the required format for ChromHMM and also splits these files up into chunks of a desired size. In the following example we binarize and split chr22 into 200kb chunks.
    

    python binarizeAlignment.py chr22_maf_sequence.csv.gz binaryFeatures chr22 200000 hg19.chrom.sizes hg19
 

If learning a model for the entire genome, you should perform the same operation on all chromosomes with the same chunk size.

## Step 3: Running ChromHMM to learn a conservation state model
Once you have binarized (and implicitly split up the sequence features for the entire genome) you can run ChromHMM to train a model to learn from those features. Using the `-n` flag will run the version of ChromHMM that resamples the genome at each iteration of the EM algorithm. To learn a 100 state model from the features you binarized at the previous step run

    java -jar ChromHMM/ChromHMM.jar LearnModel -b 1 -nobed -n 150 -d -1 -lowmem -p 12 binaryFeatures modelDirectory 100 hg19

For the ConsHMM paper this step took approximately a week, and was run with 12 cores (`-p 12`) and 4GB of RAM.

## Step 4: Generating a ChromHMM Segmentation
ChromHMM will produce a `model_100.txt` where 100 is the number of states in your model. Using this file you can generate a segmentation of the reference genome in the multiple sequence alignment, assigning a state to each base. To do this within reasonable time and memory constraints for the original paper, the segmentation was generated using the 200kb chunks we created in step 2 and then pasted together. We also split up the binarized files into separate folders for each chromosome and then ran the ChromHMM MakeSegmentation command on those folders in parallel using

    java ChromHMM.jar MakeSegmentation -b 1 -lowmem model_100.txt binaryFeatures/chr22 segmentationDirectory/chr22

To then paste the segmentations back together use

    python mergeSegmentation.py segmentationDirectory/chr22 segmentationDirectory/chr22/chr22_segmentation.bed 200000 100

You can then further merge all the chromosomes together into one segmentation file through some basic Unix commands such as:
    
    for i in {1..22} {X,Y}
    do
    zcat chr${i}/chr${i}_segmentation.bed >> GW_segmentation.bed
    done
`GW_segmentation.bed` will then contain a genome-wide segmentation.
