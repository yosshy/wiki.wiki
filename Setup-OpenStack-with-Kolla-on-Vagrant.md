この文書は、Vagrant の VM 上で Kolla (https://wiki.openstack.org/wiki/Kolla) を利用して OpenStack 環境を構築する手順です。
Vagrant VM は Ubuntu ベース、OpenStack 環境用の Docker コンテナは CentOS ベースです。

## VM の準備 (Vagrant)

aufs ベースの Docker コンテナで CentOS を使用する場合、カーネル 3.19 以降を使用する必要があります。よって、Vagrant 上で Ubuntu 15.04 の VM を作る準備をします。
http://www.vagrantbox.es/ にアクセスすると、Vagrant で利用可能な VM 一覧が表示されます。この中で Ubuntu 15.04 のテンプレートは１つしかありません。

    $ vagrant box add ubuntu1504 https://github.com/kraksoft/vagrant-box-ubuntu/releases/download/15.04/ubuntu-15.04-amd64.box

次に Vagrantfile を作ります。内容は以下の通り。

    VAGRANTFILE_API_VERSION = "2"
    
    Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
    
      config.vm.provider "virtualbox" do |vb|
        vb.customize ["modifyvm", :id, "--memory", "4096"]
      end

      config.vm.define :ubuntu1 do |spec|
        spec.vm.box = "ubuntu1504"
        spec.vm.hostname = "ubuntu1"
        spec.vm.network :private_network, ip: "192.168.33.10"
      end
    end

VM を作りましょう。

    $ vagrant up ubuntu1

何故かエラーが表示されますが、気にせず VM にログインします。

    $ vagrant ssh ubuntu1

eth1 が作成されますが、このテンプレートでは適切に設定されません。よって設定ファイル /etc/network/interfaces.d/eth1 を作成します。内容は以下の通り。

    auto eth1
    iface eth1 inet static
        address 192.168.33.10
        netmask 255.255.255.0

また、/etc/hosts を以下のように編集して、ホスト名(ubuntu1)が eth1 のIPアドレスを参照するようにしましょう。
（これをやらないと RabbitMQ のコンテナで RabbitMQ が起動しません）

    127.0.0.1       localhost
    192.168.33.10   ubuntu1

さて、Ubuntu 15.04 のパッケージ情報とパッケージを更新しましょう。

    $ sudo apt update
    $ sudo apt upgrade

アップデートが済んだら一回再起動します。

    $ sudo reboot

自動的にゲストOSからログアウトしてしまうので、再起動した頃合いを見て再ログインします。

    $ vagrant ssh ubuntu1

## Kolla のインストールと設定

必要な .deb パッケージをインストールします。

    $ sudo apt install git python-dev python-pip libffi-dev libssl-dev

必要な Python モジュールをインストールします。

    $ sudo pip install python-openstackclient ansible==1.9.4

困った事に pip が使えなくなるので、easy_install で救済します。

    $ sudo easy_install pip

Ansible 1.9.4 は docker モジュールがバグっているので、以下のパッチを当てます。

    --- /usr/local/lib/python2.7/dist-packages/ansible/modules/core/cloud/docker/docker.py.orig     2015-11-02 17:04:30.486248924 +0000
    +++ /usr/local/lib/python2.7/dist-packages/ansible/modules/core/cloud/docker/docker.py  2015-11-03 11:49:21.363269145 +0000
    @@ -930,11 +930,11 @@
                         continue
 
                 # EXPOSED PORTS
    -            expected_exposed_ports = set((image['ContainerConfig']['ExposedPorts'] or {}).keys())
    +            expected_exposed_ports = set((image['ContainerConfig'].get('ExposedPorts') or {}).keys())
                 for p in (self.exposed_ports or []):
                     expected_exposed_ports.add("/".join(p))
     
    -            actually_exposed_ports = set((container["Config"]["ExposedPorts"] or {}).keys())
    +            actually_exposed_ports = set((container["Config"].get("ExposedPorts") or {}).keys())
     
                 if actually_exposed_ports != expected_exposed_ports:
                     self.reload_reasons.append('exposed_ports ({0} => {1})'.format(actually_exposed_ports, expected_exposed_ports))

Docker をインストールします。

    $ curl -sSL https://get.docker.io  | bash

vagrant ユーザを Docker 用グループに登録します。

    $ sudo usermod -aG docker vagrant

vagrant アカウントに上記のグループ権限を反映させる事も兼ねて、一度再起動しておきましょう。

    $ sudo reboot

頃合いを見てゲストOSに再ログインします。

    $ vagrant ssh ubuntu1

Kolla のソースコードを取得し、依存する Python パッケージをインストールします。
（Kolla のブランチは stable/liberty を使用します）

    $ git clone https://git.openstack.org/openstack/kolla
    $ cd kolla
    $ git checkout stable/liberty
    $ sudo pip install -r requirements.txt
    $ sudo cp -a etc/kolla /etc

設定ファイル /etc/kolla/globals.yml を編集します。
設定ポイントは以下の通り。

- kolla_internal_address: "192.168.33.10"             ← eth1 のIPアドレス
- docker_pull_policy: "missing"
- network_interface: "eth1"
- openstack_release: "latest"
- enable_haproxy: "no"
- enable_keepalived: "no"

HAProxy のポート番号とバックエンドサービスのポート番号が同じであるため、オールインワン 環境で HAProxy を有効にするとポート番号が被ってバックエンドサービスの起動に失敗します。これを避けるため、`enable_haproxy: "no"` で HAProxy コンテナを作成しないようにします。同様に、オールインワン環境では `enable_keepalived: "no"` で不要な Keepalived も無効化します。

次に、Vagrant VM 上で使用できない KVM ではなく QEMU をハイパーバイザとして使うため、/etc/kolla/config/nova/nova-compute.conf に下記の内容を追記します。

    [libvirt]
    virt_type=qemu

## Docker コンテナの作成

コンテナ群をビルドしましょう。

    $ ./tools/build.py

かなり時間がかかりますが、必要なコンテナが生成されます。
CentOS の RPM パッケージには gnocchi 関連のパッケージがないため、gnocchi 関連コンテナ３つのビルドは失敗しますが、今回は使用しないので気にしなくて結構です。

## OpenStack 環境の構築

コンテナで OpenStack 環境を構築しましょう。

    $ sudo ./tools/kolla-ansible deploy

## OpenStack 環境構築後の設定

openrc を作成します。テンプレートは tools/openrc-example にありますが、結果的に以下の内容になります。

    export OS_PROJECT_DOMAIN_ID=default
    export OS_USER_DOMAIN_ID=default
    export OS_PROJECT_NAME=admin
    export OS_USERNAME=admin
    export OS_PASSWORD=password
    export OS_AUTH_URL=http://192.168.33.10:35357/v3

openrc の環境変数を読み込みます。

    $ source openrc

デモ用の各種仮想リソースを作成します。

    $ ./tools/init-runonce

## VM 作成

通常どおり VM を作成します。

    $ nova net-list
    $ nova keypair-add key1 > key1.pem 
    $ nova boot --image cirros --flavor 1 --key-name key1 --nic net-id=<demo-netのUUID> vm1

後は色々楽しんで下さい。