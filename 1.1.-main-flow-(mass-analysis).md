![genomon_10000_preparation](https://github.com/aokad/GenomonToolkit/blob/master/wiki/genomon_10000_preparation.png)

# 1 CGHubからsummaryとmanifestをdownload

[CGHub](https://browser.cghub.ucsc.edu/search/?state=%28live%29) からダウンロードするデータを選択します。

この時、フィルターは以下を設定します。

 - By Analyte Type = "DNA"
 - By Platform = "Illumina"

検索結果を全てcartに入れてData Browserからsummaryとmanifestをdownloadします。

# 2 summaryとmanifestをShirokane3にupload

1でdownloadした2ファイルをShirokane3にuploadします。

# 3 summaryとmanifestを分割

※ここから先はShirokane3での作業です。

summaryとmanifestを扱いやすい人数に分割します。

詳細は[split_summary](1.-split_summary) 参照

# 4 bamをdownload

※ここから先は分割したsummary, manifestごとに行います。

bamをdownloadします。

詳細は[gt_surveillance](2.-gt_surveillance) 参照

# 5 ダウンロードしたbamのチェック

CGHubからダウンロードしたbamがシングルリードかどうかチェックします。

詳細は[check_singlebam](3.-check_singlebam) 参照

# 6 summaryシートを作成

genomonで使用するsummaryシートを作成します。

詳細は[create_samplesheet](4.-create_samplesheet) 参照

# 7 Genomon実行


