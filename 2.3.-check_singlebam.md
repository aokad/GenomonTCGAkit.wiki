CGHubからダウンロードしたbamがシングルリードかどうかチェックします。

## Dependency

python >= 2.7

Python packages

 - drmaa

External script or binary.

 - samtools

## install

```
git clone {git PATH}
```

## Run

```
export DRMAA_LIBRARY_PATH=/geadmin/N1GE/lib/lx-amd64/libdrmaa.so.1.0
python {install path}/check_singlebam.py {path to working dir} {TCGA summary file} {path to bam dir} --config_file {option: config file}
```

※1: {TCGA summary file} … サマリーファイルについて 参照

※2: {path to bam dir} … [TCGAのbamディレクトリ構成について](#about_bam_directory) 参照

<br />

## Output directory

<pre>
{output root path}
 |-- /log                   # log files
 |-- /result                # チェック結果
 |-- /scripts               # running scripts
</pre>

<br />

## about_summary_file

サマリーファイルについて

CGHubからダウンロードしたファイルもしくはsplit_summaryで作成したファイルを指定しますが、以下フォーマットであれば使用できます。

<br />

|analysis_id|&nbsp;|filename|
|:-:|:-:|:-:|
|cebdbc7e-7063-4761-9fad-a79d3edbd8d1|&nbsp;|C317.TCGA-AB-2802-03B-01W-0728-08.1.bam|
|4495149d-5e25-43d4-b071-12e58c242e7d|&nbsp;|C317.TCGA-AB-2803-03B-01W-0728-08.1.bam|
|6bd3d988-ba8e-41b5-bcb9-8ad5014e2df5|&nbsp;|C317.TCGA-AB-2804-03B-01W-0728-08.2.bam|

<br />

 - ヘッダ必要
 - 列の並び順は不同
 - 上記内容をタブ区切り(.tsv)、もしくはカンマ [,] 区切り(.csv)で保存