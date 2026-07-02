# store-location-data

スマホアプリ「ついたら会員証」が利用する、日本国内チェーン店舗の位置データ配布リポジトリです。
データは固定タグ [`store-data`](../../releases/tag/store-data) の Release アセットとして公開され、
月次で自動更新されます。アプリが自動取得するため、手動ダウンロードは不要です。

## データについて

- 出典: © OpenStreetMap contributors([OpenStreetMap](https://www.openstreetmap.org/copyright))
- 本データは OpenStreetMap から抽出した派生データベースであり、
  [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/) の下で公開します。
- 内容: 主要チェーン(コンビニ・ドラッグストア・スーパー・飲食など)の店名・支店名・座標
- 形式: `manifest.json`(目次: ファイル名・件数・sha256)+ チェーン別 JSON

## ライセンス

Open Database License (ODbL) 1.0。詳細は Release 同梱の `LICENSE.txt` を参照してください。
