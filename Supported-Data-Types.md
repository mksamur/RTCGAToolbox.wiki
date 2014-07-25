<table border="1" cellspacing="0" cellpadding="0" align="left">
  <tr>
    <td width="30%" valign="top"><p><strong>Data Type   (Parameter)</strong></p></td>
    <td width="30%" valign="top"><p><strong>Description</strong></p></td>
    <td width="30%" valign="top"><p><strong>Output Object ( </strong><strong>FirehoseData)</strong></p></td>
  </tr>
  <tr>
    <td width="30%" valign="top"><p>Clinic </p></td>
    <td width="30%" valign="top"><p>Provides clinical information for each sample.   Clinical information may include stage, survival time, sex, age and more.</p></td>
    <td width="30%" valign="top"><p>fd@Clinical (data frame)</p></td>
  </tr>
  <tr>
    <td width="30%" valign="top"><p>RNAseq_Gene or/and <strong> </strong>RNAseq2_Gene_Norm </p></td>
    <td width="30%" valign="top"><p>Gene level   expression data from RNA-seq platforms. This parameter provides raw counts   and normalized values. Firehose provides 2 different algorithms for RNAseq   data processing. (Data types can be specified by using RNAseqNorm and RNAseq2Norm parameters)</p></td>
    <td width="30%" valign="top"><p>fd@ RNASeqGene, <br />
    fd@ RNASeq2GeneNorm   (data matrix)</p></td>
  </tr>
  <tr>
    <td width="30%" valign="top"><p>miRNASeq_Gene </p></td>
    <td width="30%" valign="top"><p>miRNA expression levels from next generation   sequencing platforms </p></td>
    <td width="30%" valign="top"><p>fd@ miRNASeqGene (data matrix)</p></td>
  </tr>
  <tr>
    <td width="30%" valign="top"><p>CNA_SNP </p></td>
    <td width="30%" valign="top"><p>Segmented copy   number alterations (in somatic cells)</p></td>
    <td width="30%" valign="top"><p>fd@ CNASNP (data   frame)</p></td>
  </tr>
  <tr>
    <td width="30%" valign="top"><p>CNV_SNP </p></td>
    <td width="30%" valign="top"><p>Segmented copy number variations (in germline cells)</p></td>
    <td width="30%" valign="top"><p>fd@ CNVSNP (data frame)</p></td>
  </tr>
  <tr>
    <td width="30%" valign="top"><p>CNA_Seq </p></td>
    <td width="30%" valign="top"><p>Copy number   alterations provided by next generation sequencing platforms</p></td>
    <td width="30%" valign="top"><p>fd@ CNAseq (data   frame)</p></td>
  </tr>
  <tr>
    <td width="30%" valign="top"><p>CNA_CGH </p></td>
    <td width="30%" valign="top"><p>Copy number alterations provided by CGH array   platforms</p></td>
    <td width="30%" valign="top"><p>fd@ CNACGH (a list of FirehoseCGHArray objects )</p></td>
  </tr>
  <tr>
    <td width="30%" valign="top"><p>Methylation </p></td>
    <td width="30%" valign="top"><p>Methylation data provided by array platforms </p></td>
    <td width="30%" valign="top"><p>fd@ Methylation (a   list of FirehoseMethylationArray object)</p></td>
  </tr>
  <tr>
    <td width="30%" valign="top"><p>Mutation </p></td>
    <td width="30%" valign="top"><p>Gene level mutation information matrix </p></td>
    <td width="30%" valign="top"><p>fd@ Mutations (data frame)</p></td>
  </tr>
  <tr>
    <td width="30%" valign="top"><p>mRNA_Array </p></td>
    <td width="30%" valign="top"><p>Gene level   expression data provided by array platforms</p></td>
    <td width="30%" valign="top"><p>fd@ mRNAArray(a list   of FirehosemRNAArray   objects )</p></td>
  </tr>
  <tr>
    <td width="30%" valign="top"><p>miRNA_Array </p></td>
    <td width="30%" valign="top"><p>miRNA expression   data provided by array platforms</p></td>
    <td width="30%" valign="top"><p>fd@ miRNAArray (a   list of  FirehosemRNAArray objects)</p></td>
  </tr>
  <tr>
    <td width="30%" valign="top"><p>RPPA </p></td>
    <td width="30%" valign="top"><p>Reverse phase protein array (RPPA) expression</p></td>
    <td width="30%" valign="top"><p>fd@ RPPAArray(a list of  FirehosemRNAArray objects)</p></td>
  </tr>
</table>