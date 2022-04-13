```
## Docker
cd /tmp
tar -zxvf ./setup20220218-utils.tar.gz
tar -zxvf ./setup20220218-docker.tar.gz
sudo rpm -ivh ./setup20220218-utils/*
sudo rpm -ivh ./setup20220218-docker/*
sudo systemctl start docker
sudo systemctl status docker
sudo systemctl enable docker

## Compose 
cd /tmp
tar -zxvf ./setup20220218-compose.tar.gz
sudo cp ./setup20220218-compose/docker-compose /usr/local/bin/
sudo chmod +x /usr/local/bin/docker-compose
sudo /usr/local/bin/docker-compose --version

sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose


# Image Pull
cd /tmp
tar -zxvf ./setup20220218-docker-images.tar.gz # /tmpの容量が足りなければ/var/tmpなど別の場所に解凍する（cd /var/tmp ;で移動してから tar -zxvf /tmp/setup20220218-docker-images.tar.gz とするなど。tarコマンドは解凍したファイルがカレントディレクトリに展開される）
cd setup20220218-docker-images
sudo docker load -i gitlab-ce-14.9.2.tar
sudo docker images # Dockerイメージを確認


# GitLabの起動
cd ~ # ホームディレクトリに移動
mkdir gitlab
cd gitlab
vi docker-compose.yml

＝＝＝＝＝＝
version: '3.8'
services:
  gitLab:
    image: 'gitlab/gitlab-ce:14.9.2-ce.0'
    restart: always
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://IPアドレス:8080'
        gitlab_rails['initial_root_password'] = "password"
        gitlab_rails['initial_shared_runners_registration_token'] = "token"
        registry_external_url "http://IPアドレス:4567"
        nginx['listen_port'] = 80
        registry_nginx['listen_port'] = 4567
    ports:
      - '8080:80'
      - '443:443'
      - '2222:22'
      - '8001:8001'
      - '4567:4567'
    volumes:
      - 'gitlab_config:/etc/gitlab'
      - 'gitlab_logs:/var/log/gitlab'
      - 'gitlab_data:/var/opt/gitlab'
volumes:
  gitlab_config:
  gitlab_logs:
  gitlab_data:
＝＝＝＝＝＝


sudo docker-compose up -d

sudo docker-compose logs -f --tail 100 # 末尾100行ログを監視、Ctrl+Cで抜ける
curl localhost:8080 #HTMLが何かしら返ってくればOK


【GitLabコンテナレジストリ機能へのdocker login、docker push、docker pull】


①/etc/docker/daemon.jsonを作成し、中に以下の内容を記載し保存。
　※GitLabがhttpsでなくhttpで動いているので、tls通信無しでdocker pullをするための設定。dockerコマンドはデフォルトだとtls通信必須で動いている為。
　※IPアドレスは、GitLabが動いているサーバーのIPアドレス。

{
  "insecure-registries":["IPアドレス:4567"]
}

②dockerデーモンを再起動。
sudo systemctl restart docker

■docker login/logoutコマンド

sudo docker login IPアドレス:4567
　※ID/PASSWORDを要求されるが、GitLabのユーザーID/パスワードでログインする。
sudo docker logout IPアドレス:4567

■docker pull

sudo docker pull IPアドレス:4567/root/test01
sudo docker pull IPアドレス:4567/root/test01:latest
　※ポート番号/の後ろは、GitLabのグループID/プロジェクトID。git cloneするURLと同じような形式。タグを省略すればlatestがpullされる。

■docker push
※前述の通り、事前にdocker loginが必要。

sudo docker push IPアドレス:4567/root/test01
　※全体的にpullと同じ形式。

```