## A simple three steps workflow

Lets learn CWL based on a simple flat three steps workflow. Workflow will make a BigWig file from a bam file. BigWig file will represent the reads or fragment coverage for the particular genome (mm9/mm10/hg19/xenTro7/etc). To do so I will use [bedtools](https://github.com/arq5x/bedtools2) ```genomecov``` subcommand then I have to ```sort``` and finally to run ```bedGraphToBigWig``` from [UCSC userApps package](http://hgdownload.cse.ucsc.edu/admin/exe/). I would like to have a workflow that accepts ChIP-Seq and RNA-Seq data. To create a coverage file I will use *bedtools genomecov* with following args: 
+ *-g* GenomeFile - chromosome sizes for the genome
+ *-ratio* For all the data I have normalization coefficient
+ *-split* To show splicing for RNA-Seq data (A small notice ChIP-seq data do not have splices but might have a gap in a read if some one uses bowtie2 for instance, so this param should not affect ChIP-seq data too much I'm going to use it by default, but of course we can make it optional)
+ *-bg* To output data in BedGraph format
+ *-fs* To use fragmentize instead of reads
+ *-strand*, *-pc* - other optional args

These args describe different behavior for different data sets that I have RNA/ChIP single/pair stranded/unstranded.

**It is good to wrap each tool in separate .cwl file to avoid possible ID conflicts**

I'm going to create three separate wrappers for each individual tool.

### bedtools

To see the list of the args run ```bedtools genomecov```
ex:
```
Tool:    bedtools genomecov (aka genomeCoverageBed)
Version: v2.25.0
Summary: Compute the coverage of a feature file among a genome.

Usage: bedtools genomecov [OPTIONS] -i <bed/gff/vcf> -g <genome>

Options: 
        -ibam           The input file is in BAM format.
                        Note: BAM _must_ be sorted by position
        ...
        -bg		Report depth in BedGraph format. For details, see:
			genome.ucsc.edu/goldenPath/help/bedgraph.html
        ...
```
Now I know the list of args, base command and I'm ready to write few lines of CWL file. To wrap a command line tool I will use YAML syntax and the object for the command line tool is  [CommandLineTool](http://common-workflow-language.github.io/draft-2/#commandlinetool) class ). To execute my first tool I have to specify: *baseCommand, inputs, outputs*.
```yaml
class: CommandLineTool

description: |
  Tool:    bedtools genomecov (aka genomeCoverageBed)
  Sources: https://github.com/arq5x/bedtools2
  Summary: Compute the coverage of a feature file among a genome.
  Usage: bedtools genomecov [OPTIONS] -i <bed/gff/vcf> -g <genome>
inputs: []
outputs: []
baseCommand: ["bedtools", "genomecov"]
```
From the help I know that genomecov requires -i if it is bed/gff/vcf file formats or -ibam if it is bam format. 

