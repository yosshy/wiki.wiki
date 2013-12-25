[osclient](https://github.com/yosshy/osclient)とは、OpenStack の各種コンポーネントを Python スクリプトで簡単かつ統一的に操作する為に作成した統合 OpenStack クライアントライブラリです（[日本語README](https://github.com/yosshy/osclient/blob/master/README.ja.md)）。

本来、python-novaclient や python-cinderclient はオブジェクト指向プログラミング(OOP)で比較的容易に扱えるように出来ていますが、残念ながらコンポーネントをまたいで全体的にOOPでプログラミングするようには出来ていません。これが可能であれば、例えばOpenStackのシナリオテストが容易に記述できるようになります。  
osclient はそれを可能にする目的で作成されました。

現時点でサポートしているコンポーネントは以下の通りです。
* Nova
* Cinder
* Keystone
* Neutron

使い方を見てみましょう。
[サンプル](https://github.com/yosshy/osclient/blob/master/sample)がありますので、こちらを見て下さい。

まずは冒頭の変数部分を自分の環境に合わせて設定します。


    TEST_NAME = 'test_%s' % random.randint(1, 1000)
    PRIVATE_CIDR = '192.168.9.0/24'
    PRIVATE_GATEWAY = '192.168.9.254'
    PRIVATE_ADDRESS_START = '192.168.9.10'
    PRIVATE_ADDRESS_END = '192.168.9.240'
    FLAVOR = 'm1.tiny'
    IMAGE='cirros-0.3.0-x86_64'

環境変数に設定されたクレデンシャルを使って、操作用のオブジェクトを作成します。

    o = osclient.OpenStackClient()

## ユーザ／テナント操作

テスト用のテナントと管理ユーザを作りましょう。

    admin_role = o.Role.find(name='admin')
    tenant = o.Tenant.create(TEST_NAME)
    user = o.User.create(TEST_NAME, password=o.os_password, tenant=tenant)
    user.add_role(admin_role, tenant=tenant)

作成したテストユーザで操作する為のオブジェクトを作成します。

    o1 = osclient.OpenStackClient(username=TEST_NAME, tenant_name=TEST_NAME)

o はクレデンシャルで定義されたユーザの操作オブジェクト、o1 はテスト用ユーザの操作オブジェクトです。

## ネットワーク操作

パブリックネットワークのオブジェクトを取得します。

    public_network = o1.Network.find(name='public')

テストテナント用のプライベートネットワークとサブネットを作りましょう。

    private_network = o1.Network.create(TEST_NAME, tenant=tenant)
    private_subnet = o1.Subnet.create(TEST_NAME,
                                        cidr=PRIVATE_CIDR,
                                        gateway=PRIVATE_GATEWAY,
                                        allocation_pools=[{
                                            'start': PRIVATE_ADDRESS_START,
                                            'end': PRIVATE_ADDRESS_END
                                            }],
                                        network=private_network,
                                        tenant=tenant)

パブリックネットワークとプライベートネットワークを繋ぐルータも必要ですね。

    router = o1.Router.create(TEST_NAME, network=public_network)
    router.connect_internal(private_subnet)

## VM 操作

まずはフレーバオブジェクトを取得します。

    flavor = o1.Flavor.find(name=FLAVOR)

イメージオブジェクトも取得します。

    image = o1.Image.find(name=IMAGE)

キーペアは新しく作りましょうか。

    keypair = o1.Keypair.create(TEST_NAME)

VM インスタンスを作ってみましょう。

    vm = o1.Server.create(TEST_NAME,
                            image=image,
                            flavor=flavor,
                            keypair=keypair,
                            network=private_network)

VM インスタンスのステータスが ACTIVE か ERROR になるのを待ちます。

    vm = wait_for_state(vm, ['ACTIVE', 'ERROR'], timeout=30)

VM インスタンスの仮想 NIC のポートを取得します。

    port = o1.Port.find(device_id=vm.id)

フローティングIPを設定してみましょう。

    fip = o1.FloatingIP.create(public_network, port=port)

セキュリティグループの設定も必要ですね。

    sg = o1.SecurityGroup.find(name='default', tenant_id=tenant.id)
    sgrule = o1.SecurityGroupRule.create(
            security_group=sg, direction='ingress',
            port_range_min=22, port_range_max=22, protocol='tcp',
            remote_ip_prefix='0.0.0.0/0')

VM インスタンスを作成したところで、IPython シェルを立ち上げる事も出来ます。

    IPython.embed()

## まとめ

いかがでしたでしょうか？全体的に統一感のあるOOPになっているのではないでしょうか。  
特にネットワーク操作は、python-neutronclient が他のライブラリと異なる構造をしているため、osclient で独自に実装した部分です。

今後は Glance 等の他コンポーネントのサポートや、基底クラスを統一化する為に各クライアントライブラリコードの吸収を行いたいと考えています。
