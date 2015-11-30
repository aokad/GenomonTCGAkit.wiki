genomonで使用するsummaryシートを作成します。

このとき、check_singlebamの結果ファイルを渡すと使用するbamを選別しますが、なければ選別しません。

## Dependency

python >= 2.7

## install

```
git clone {git PATH}
```

## Run

```
python {install path}/create_samplesheet.py {output_file} {summary file} {path to bam dir} {bam check_result file} --config_file {option: config file}
```

※1: {summary file} … サマリーファイルについて 参照

※2: {path to bam dir} … [TCGAのbamディレクトリ構成について](#about_bam_directory) 参照

<br />

## Output directory

<pre>
{output root path}
 |-- {sample sheet}          # sample sheet (csv format)
</pre>

<br />

## about_summary_csv

サマリーファイルについて

CGHubからダウンロードしたファイルもしくはsplit_summaryで作成したファイルを指定しますが、以下フォーマットであれば使用できます。

<br />

|barcode|disease|sample_type|sample_type_name|filename|analysis_id|published|modified|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|TCGA-2J-AAB1-01A-11D-A40W-08|PAAD|TP|1|C546.TCGA-2J-AAB1-01A-11D-A40W-08.1.bam|ea927d07-8129-4dcb-a0dc-bc86e33bca6c|2015-02-12|2015-04-14|
|TCGA-2J-AAB1-10A-01D-A40W-08|PAAD|NB|10|C546.TCGA-2J-AAB1-10A-01D-A40W-08.2.bam|beec1eee-2b7a-4b06-ae40-eff0a84c7265|2015-02-12|2015-06-24|
|TCGA-2J-AAB4-10A-01D-A40W-08|PAAD|NB|10|C546.TCGA-2J-AAB4-10A-01D-A40W-08.1.bam|e26763b7-74ae-4c00-8bae-b8cc22648e99|2015-02-12|2015-06-11|

<br />

 - ヘッダ必要
 - 列の並び順は不同
 - 上記内容をタブ区切り(.tsv)、もしくはカンマ [,] 区切り(.csv)で保存