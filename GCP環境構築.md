GCP([Google Cloud](https://cloud.google.com/))を使って学習環境を構築するための方法です。  
Google Cloudに時間課金してGPU付きのサーバを利用して学習させるものです。  
クラウドサービスを使って学習を行う場合、Colabと同じインスタンスを起動できること、スポットインスタンスという割安のVMを使えることから、GCPを利用することがおすすめです。

またGCPでなるべく低コストで学習を回すための手法はこちらのエントリが参考になります。  
[GCPでできるだけ安くディープラーニング \| Hiho's Blog](https://blog.hiroshiba.jp/gcp-low-cost-deeplearning/)

- GCPでアカウントを取得
- GCEでColabと同じ条件のインスタンスを起動  
https://console.cloud.google.com/marketplace/product/colab-marketplace-image-public/colab
- インスタンスイメージでマシンイメージを保存
- 元のインスタンスを削除
- スポットインスタンスで先程保存したマシンイメージを起動

