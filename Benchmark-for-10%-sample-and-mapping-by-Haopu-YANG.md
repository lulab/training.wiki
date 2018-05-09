In order to save time, we can subtract a part of the .fastq file in order to test whether the whole pipeline work. Now I am going to substract the first $1/10$ from 9 given examples and go through the whole preprocessing, cutadapting, mapping and summary.  

### Subtract a piece from each example
```bash
#!/bin/bash
#Current working directory should be ~/projects/exRNA/hcc_examples
mkdir subset
#Get file
for i in AfterSurgery_1 AfterSurgery_2 AfterSurgery_3 BeforeSurgery_1 BeforeSurgery_2 BeforeSurgery_3 NC_1 NC_2 NC_3;
do
 echo "Sub ${i}.fastq"
 totallines=$(wc -l /home/yanghaopu/projects/exRNA/hcc_example/00.rawdata/${i}.fastq | awk '{print $1}')
 sublines=$(expr $totallines  - $totallines % 40)
 sublines=$(expr $sublines / 10)
echo "Before cut LINES = $totallines , after cut LINES = $sublines"
time head -n $sublines /home/yanghaopu/projects/exRNA/hcc_example/00.rawdata/${i}.fastq > /home/yanghaopu/projects/SmallSubset/${i}.fastq
done
```

### Preprocessing and Mapping

I did this by modifying [this instruction](https://youngleebbs.gitbook.io/bioinfo-training/part-ii/1.preprocessing_mapping_qc) and my bash code, which is quite bulky and easy, will be uploaded later. Codes are mostly like this
```bash
#cutadapt fisrt. 
mkdir ~/projects/01.preprocess
for i in `ls /home/yanghaopu/projects/00.rawdata | egrep -v 'zip|html'`;
do j=${i%.*};
echo $j;
cutadapt -u -100 -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC -m 16 --trim-n --too-short-output=/home/yanghaopu/projects/01.preprocess/${j}.tooShort.fastq -o ~/projects/01.preprocess/${j}.cutadapt.fastq ~/projects/00.rawdata/${j}.fastq >> ~/projects/log/${j}.cutadapt.log 2>>~/projects/log/${j}.cutadapt.err;
done

#remove rRNA
for i in `ls /home/yanghaopu/projects/00.rawdata | egrep -v 'zip|html'`;
do j=${i%.*};
echo $j;
mkdir /home/yanghaopu/projects/03.mapping/$j /home/yanghaopu/projects/03.mapping/$j/no_rRNA
bowtie2 -p 4 --fr  --sensitive-local --un /home/yanghaopu/projects/03.mapping/$j/no_rRNA/$j.no_rRNA.fq -x /home/yanghaopu/projects/src/rRNA_exon /home/yanghaopu/projects/01.preprocess/$j.cutadapt.fastq -S /home/yanghaopu/projects/03.mapping/$j/no_rRNA/$j.rRNA_exon.sam > /home/yanghaopu/projects/log/$j.rm_rRNA.log 2> /home/yanghaopu/projects/log/$j.rm_rRNA.err

#map to human genome






for i in BeforeSurgery_1 BeforeSurgery_2 BeforeSurgery_3 AfterSurgery_1 AfterSurgery_2 AfterSurgery_3 NC_1 NC_2 NC_3; 
do echo "Mapping $i to hg"; 
#Get timing benchmark
time bowtie2 --sensitive-local -x /BioII/lulab_b/shared/genomes/human_hg38/index/bowtie2_hg38_index/GRCh38_p10 -S 03.mapping/$i/09.hg38/$i.hg38.sam --un ./03.mapping/$i/09.hg38/$i.no_hg38.fastq ./02.rRNA/$i/$i.no_rRNA.fastq > 03.mapping/$i/09.hg38/$i.hg38.log; 
done
```


### Result

The result seems somewhat bizarre and might need rectifying. 
![](aaa.png)
You can check the first tab in [this .xlsx file](https://www.dropbox.com/s/adth88loasyjglg/Sum.xlsx?dl=0) and the percentage is shown here: 


| Sample           	| w/o rRNA 	| miRNA   	| Y_RNA  	| snRNA   	| srpRNA 	| tRNA   	| lncRNA 	| mRNA   	| others 	|
|------------------	|----------	|---------	|--------	|---------	|--------	|--------	|--------	|--------	|--------	|
| Before Surgery 1 	| 100%     	| 50.133% 	| 4.301% 	| 19.077% 	| 0.132% 	| 0.070% 	| 0.860% 	| 4.674% 	| 1.442% 	|
| Before Surgery 2 	| 100%     	| 42.286% 	| 3.937% 	| 20.304% 	| 0.432% 	| 0.125% 	| 0.505% 	| 3.406% 	| 3.272% 	|
| Before Surgery 3 	| 100%     	| 40.037% 	| 4.504% 	| 26.504% 	| 0.152% 	| 0.073% 	| 0.634% 	| 4.905% 	| 1.446% 	|
| After Surgery 1  	| 100%     	| 33.140% 	| 6.337% 	| 33.697% 	| 0.206% 	| 0.130% 	| 1.099% 	| 5.402% 	| 2.512% 	|
| After Surgery 2  	| 100%     	| 51.294% 	| 2.299% 	| 23.884% 	| 0.345% 	| 0.090% 	| 0.462% 	| 2.876% 	| 2.745% 	|
| After Surgery 3  	| 100%     	| 28.082% 	| 6.188% 	| 41.277% 	| 0.154% 	| 0.108% 	| 1.019% 	| 5.257% 	| 1.618% 	|
| NC 1             	| 100%     	| 32.969% 	| 3.033% 	| 59.009% 	| 0.022% 	| 0.040% 	| 0.372% 	| 3.608% 	| 0.763% 	|
| NC 2             	| 100%     	| 29.542% 	| 2.858% 	| 61.278% 	| 0.020% 	| 0.044% 	| 0.480% 	| 3.710% 	| 0.688% 	|
| NC 3             	| 100%     	| 35.948% 	| 3.544% 	| 17.732% 	| 0.018% 	| 0.051% 	| 0.438% 	| 3.864% 	| 0.872% 	|


Thus we can check the distribution of each type of RNAs by taking weighted average. A pie chart is shown below; a boxplot can also show the distribution but not as clear. 
```r
avg <- c(0.381592 , 0.041112 , 0.336402 ,0.001645 ,0.000812 ,0.006523 ,0.041891 ,0.017065 )
Category <- c('miRNA', 'piRNA', 'y_RNA', 'snRNA', 'srpRNA', 'lncRNA', 'mRNA', 'Others')
library(ggplot2)
df <- data.frame(avg, Category)
bp <- ggplot(df, aes(x='', y=avg, fill=Category)) +geom_bar(width = 1, stat = 'identity')
pie <- bp + coord_polar("y", start = 0)
pie
```
### Time cost
Also I did time counting for such mapping. 

|                 	|Take out first 1/10  |mapping to hg38(ms) 	| miRNA(ms) 	| piRNA(ms)   	| YRNA(ms)    	| snRNA(ms)   	| srpRNA(ms)  	| tRNA(ms)    	| lncRNA(ms)  	| mRNA(ms)    	|
|-----------------	|---------------------|  ---------------------	|-----------	|-------------	|-------------	|-------------	|-------------	|-------------	|-------------	|-------------	|
| BeforeSurgery_1 	| 34810 | 38989                	| 7712      	| 10785       	| 8963        	| 4444        	| 4707        	| 4734        	| 13949       	| 15700       	|
| BeforeSurgery_2 	| 34217 | 56311                	| 9817      	| 9540        	| 8774        	| 4979        	| 4610        	| 4868        	| 14926       	| 19275       	|
| BeforeSurgery_3 	| 36298 | 38847                	| 11839     	| 10325       	| 9763        	| 4510        	| 4285        	| 4733        	| 13714       	| 17562       	|
| AfterSurgery_1  	| 42810                	| 7863      	| 11648       	| 12527       	| 4733        	| 5301        	| 5012        	| 15272       	| 19218       	|
| AfterSurgery_2  	|1106(??) | 45145                	| 8808      	| 9208        	| 9702        	| 4423        	| 4573        	| 4558        	| 15256       	| 18711       	|
| AfterSurgery_3  	| 19927 | 41328                	| 7362      	| 11191       	| 13066       	| 4779        	| 5605        	| 5330        	| 14657       	| 19787       	|
| NC_1            	| 35511 | 42368                	| 8887      	| 11798       	| 16301       	| 4976        	| 5157        	| 4738        	| 13896       	| 20799       	|
| NC_2            | 35033 | 43577                	| 7615      	| 9876        	| 17203       	| 4952        	| 5031        	| 5506        	| 14128       	| 20036       	|
| NC_3            	| 34953 | 46508                	| 7920      	| 9908        	| 15518       	| 5093        	| 5152        	| 6004        	| 13713       	| 20917       	|
| Avg             	| | 40653.667        	| 8647      	| 10475.444 	| 12424.111 	| 4765.444 	| 4935.667 	| 5053.667 	| 14390.111 	| 19111.667 	|


Mapping for such file with total lines of $10^6$ would take $10^2$s for each, which is pretty quick. But the wc was pretty slow, which takes $10^2$s for line counting each time and $10^2-10^3$s for subtracting.