download bam files from CGHub.

## Dependency

python >= 2.7

Python packages

 - drmaa

External script or binary.

 - gtdownload
 - xmlsplitter.pl

## install

```
git clone https://github.com/aokad/gt_surveillance.git
```

## Run

注意：通信が多くなるので、lmemで実行しましょう。

```
qlogin -l lmem
もしくは
ssh scl05 (or scl06)

export DRMAA_LIBRARY_PATH=/geadmin/N1GE/lib/lx-amd64/libdrmaa.so.1.0
python {install path}/gt_surveillance.py {output root path} {key file} {manifest download from CGHub}
```

## Output directory

<pre>
{output root path}
 |-- /data                  # downloaded bam files
 |-- /log                   # log files
 |-- /manifests             # manifests splitted 1
 |-- /scripts               # running scripts
</pre>

※ dataディレクトリについては、[TCGAのbamディレクトリ構成について](#about_bam_directory) 参照

<br />