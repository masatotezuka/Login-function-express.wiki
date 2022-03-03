## 1. レポジトリをローカルにクローンする.
`git clone https://github.com/masatotezuka/Login-function-express.git`

## 2 npmのインストール
`npm i`

## 3. MySQLの起動
`brew services start mysql;`

`mysql --user="usename" --password="password";`

`CREATE USER 'root'@'127.0.0.1' IDENTIFIED BY 'tezukamasato1370';`

`CREATE DATABASE db_dev;`

`GRANT ALL PRIVILEGES ON db_dev.* TO root@'127.0.0.1';`

## 4. DBマイグレーション（MySQL）
`npx sequelize-cli db:migrate`

## 5. サーバーを立ち上げる
`npm start`
