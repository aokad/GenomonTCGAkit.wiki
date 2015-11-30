CGHubからダウンロードしたsummary.tsvとmanifest.xmlを分割します。

diseaseごと、200人ごとに分割します。分割後のサンプル数は1人が持つサンプルの数によりますが、tumorとnormalが必ず存在するため、最少で400、最大で1000程度です。

※サンプル数が少ない場合等、この処理は必須ではありません。

## Dependency

python >= 2.7

## install

```
git clone {git PATH}
```

## Run

```
python {install path}/split_summary.py {output_dir} {summary file} {manifest file}
```

## Output directory

<pre>
{output root path}
 |-- /summary                  # 分割したサマリ
 |-- /manifest                 # 分割したマニフェスト
 |-- download_list.csv         # ダウンロード対象一覧
</pre>

PAADの実行例

<pre>
{output root path}
 |-- download_list.csv
 |-- manifest
 |     |-- manifest_PAAD_000.xml
 |     |-- manifest_PAAD_001.xml
 |     |-- manifest_PAAD_002.xml
 |     |-- manifest_PAAD_003.xml
 |-- summary
       |-- summary_PAAD_000.csv
       |-- summary_PAAD_001.csv
       |-- summary_PAAD_002.csv
       |-- summary_PAAD_003.csv
</pre>

download_list.csvの例

出力されるsummaryを全て結合したものです。

<pre>
person,study,barcode,disease,disease_name,sample_type,sample_type_name,analyte_type,library_type,center,center_name,platform,platform_name,assembly,filename,files_size,checksum,analysis_id,aliquot_id,participant_id,sample_id,tss_id,sample_accession,published,uploaded,modified,state,reason
TCGA-2J-AAB1,TCGA,TCGA-2J-AAB1-01A-11D-A40W-08,PAAD,Pancreatic adenocarcinoma,TP,1.0,DNA,WXS,BI,BI,ILLUMINA,Illumina,HG19_Broad_variant,C546.TCGA-2J-AAB1-01A-11D-A40W-08.1.bam,66304988253.0,9ff0af012e2fbbf2edd7c9bd443bf202,ea927d07-8129-4dcb-a0dc-bc86e33bca6c,3654586b-e1d2-42e7-8560-b339bd5e3488,75119d1a-93e5-4ae7-9d60-69ee929a0772,b83d846d-1b92-430c-a98e-352fcd24c0ab,2J, ,2015-02-12,2015-02-12,2015-04-14,Live,
TCGA-2J-AAB1,TCGA,TCGA-2J-AAB1-10A-01D-A40W-08,PAAD,Pancreatic adenocarcinoma,NB,10.0,DNA,WXS,BI,BI,ILLUMINA,Illumina,HG19_Broad_variant,C546.TCGA-2J-AAB1-10A-01D-A40W-08.2.bam,9382758709.0,b657e7af13dd1505844c9608456a554b,beec1eee-2b7a-4b06-ae40-eff0a84c7265,8a1fecb6-04f4-413a-bed8-63fce4ac7072,75119d1a-93e5-4ae7-9d60-69ee929a0772,17846bf5-52cf-413d-b028-5cba69d1309e,2J, ,2015-02-12,2015-02-12,2015-06-24,Live,
(略)
</pre>
