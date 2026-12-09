チーム会計ノート PWA

【公開方法】
1. ZIPを解凍します。
2. フォルダ内の index.html / manifest.webmanifest / sw.js / icons フォルダを、
   同じ階層構成のままHTTPS対応Webサーバーへアップロードします。
3. 公開URLをiPhoneのSafariで開きます。
4. 共有ボタン →「ホーム画面に追加」→「追加」でインストールします。

【重要】
・PWAとしてService Workerを使うにはHTTPSが必要です（localhostを除く）。
・記帳データは端末・ブラウザ内のlocalStorageに保存されます。別端末とは同期されません。
・ブラウザのデータ消去や端末故障に備え、JSONバックアップを定期保存してください。
・基本の記帳・集計・CSV/JSON機能はオフライン利用できます。
・Excel（.xlsx）の入出力はSheetJSをCDNから読み込むため、初回利用時などに通信が必要です。
・このZIPはPWA一式です。HTTPSサーバーへの公開作業は別途必要です。
