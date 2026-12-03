# サードパーティ ソフトウェアとライセンス

このアプリは、以下の第三者ソフトウェアを実行時に読み込みます。

## ONNX Runtime Web

- 提供元: Microsoft / ONNX Runtime contributors（https://onnxruntime.ai）
- ライセンス: **MIT License**（[licenses/MIT.txt](licenses/MIT.txt)）
- 実行時に CDN（jsDelivr）から読み込まれます。このリポジトリには同梱していません。

## 推論モデルについて

アプリが読み込む学習済みモデル（ONNX）はこのリポジトリには含まれていません。モデルは Ultralytics の YOLO 系フレームワークで作成されたもので、利用・再配布には Ultralytics のライセンス（AGPL-3.0、https://ultralytics.com/license）の条件が適用されます。
