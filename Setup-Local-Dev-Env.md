# ローカル開発環境の構築手順

## 1. mongodbの環境を構築する

1. [VirtualBox](https://www.virtualbox.org/wiki/Downloads)をインストールする
1. [Vagrant](https://www.vagrantup.com/downloads.html)をインストールする
1. 以下のコマンドを実行し、VM上にmongodbを起動する

    ```bash
cd {適当なディレクトリ}
git clone --recursive https://github.com/bobthecow/vagrant-mongobox.git mongobox
cd mongobox
vi Vagrantfile
#** ↓の１行を編集 (27018 → 27017)
-config.vm.forward_port 27017, 27018 # 編集前
+config.vm.forward_port 27017, 27017 # 編集後
#**
# 時間がかかります。。
vagrant up
    ```

## 2. mongodbを初期化し、APIサーバを起動する
 
```bash
cd {適当なディレクトリ}
git clone https://github.com/TeijigoTeaTime/meshido-backend.git
cd meshido-backend
npm install
npm run init-db
npm run start-dev
```

----

## APIサーバとmongodbの停止手順

* APIサーバはコンソール上で `Ctrl+C` で停止できます

* mongodb（が動いているVM）は以下のコマンドで停止します

    ```bash
cd mongobox
vagrant halt 
    ```