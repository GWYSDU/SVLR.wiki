Welcome to the SVLR wiki!


# Input
SVLR accepts read alignments in SAM/MAF format with aligner-NGMLR/LAST. 

 
To start with read alignments:  
`java DataInput alignments.sam(.maf)`

# Output
SVLR outputs structural variants results in csv format.  
This produces seven output.csv files, and every file includes one SV that was detected by the default parameter.   
If you want to adjust the parameter, you can open the file Parameter_Setting.java and modify the parameter directly.
