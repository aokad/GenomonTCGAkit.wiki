TCGAのbamディレクトリ構成について

CGHubからダウンロードしたbamは以下のディレクトリ構成になっています。

上記ツールでbamディレクトリを指定する際は以下の <font color=FF0099>{bam root path}</font> を指定してください。

<pre>
<font color=FF0099>{bam root path}</font>
 |-- {analysis_id 1}
 |     |-- {filename 1}
 |     |-- {filename 1}.bai
 |
 |-- {analysis_id 1}.gto
 |
 |-- {analysis_id 2}
 |     |-- {filename 2}
 |     |-- {filename 2}.bai
 |
 |-- {analysis_id 2}.gto
 |
 |-- {analysis_id 3}
 |     |-- {filename 3}
 |     |-- {filename 3}.bai
 |
 |-- {analysis_id 3}.gto
 </pre>

例

<pre>
<font color=FF0099>~/TCGA_SKCM/data/</font>
 |-- 09f5e55c-3c3f-47b6-8329-d0d83e40f69d
 |     |-- C828.TCGA-BF-A1PX-01A-12D-A19A-08.2.bam
 |     |-- C828.TCGA-BF-A1PX-01A-12D-A19A-08.2.bam.bai
 |
 |-- 09f5e55c-3c3f-47b6-8329-d0d83e40f69d.gto
 |
 |-- 0cb7ee60-c7b6-457a-a987-77a66daa05ba
 |     |-- C828.TCGA-BF-A1Q0-01A-21D-A19A-08.2.bam
 |     |-- C828.TCGA-BF-A1Q0-01A-21D-A19A-08.2.bam.bai
 |
 |-- 0cb7ee60-c7b6-457a-a987-77a66daa05ba.gto
 |
 |-- 108649a6-855e-4785-a8c6-c2eae09302ec
 |     |-- C828.TCGA-BF-A3DN-10A-01D-A20D-08.1.bam
 |     |-- C828.TCGA-BF-A3DN-10A-01D-A20D-08.1.bam.bai
 |
 |-- 108649a6-855e-4785-a8c6-c2eae09302ec.gto
</pre>

<br />