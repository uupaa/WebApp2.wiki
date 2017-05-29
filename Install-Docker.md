[Docker Community Edition for Mac](https://store.docker.com/editions/community/docker-ce-desktop-mac?tab=description) から Docker.dmg をダウンロードしインストールします。

```sh
docker --version

> Docker version 17.03.1-ce, build c6d412e
```

必要に応じて以下の設定を行ってください(よくわからない場合は何もせずそのままにしてください)

- 特定のディレクトリをコンテナと共有するには、 Docker for Mac -> preferences -> Fire Sharing で共有したいディレクトリを追加し、 Apply & Restart ボタンをクリックします

- Docker に割り当てる CPU と RAM は preferences -> Advanced で変更できます。 Disk Image の格納場所も確認できます

