（本稿は「OpenStack (2枚目) Advent Calendar 2014」の 12/17 分です）

### はじめに

「OpenStack (2枚目) Advent Calendar 2014」の 12/4 分「[[続）モンキー・パ●チ]]」で取ったコールトレースだと見ていて何がなんだか分からないので、シーケンス図にしてみました。
矢印の上の「番号-番号;コード」の番号は[コールトレース](https://gist.github.com/yosshy/94473483f34dc58c8d35#file-boot-log)の行番号です。

![nova boot シーケンス図](image/boot.png)

順にいくつかトピックを見て行きましょう。

### nova-api からの呼出先の変更（nova-scheduler→nova-conductor)

従来、VM 作成や VM 移動（マイグレーション）は、ユーザからの REST リクエストを nova-api が受け取った後、nova-api⇒nova-scheduler⇒nova-compute の順番で処理が進んでいました。nova-scheduler が VM 作成先や VM 移動先の nova-compute を選択し、その nova-compute にリクエストを転送していました。これを「nova-scheduler の proxy」と表現する事があります。

しかし、VM 作成、VM 移動（ライブ、コールド、エバキュエート）と VM 操作が増えると、それぞれに nova-scheduler にメソッドを用意しなければなりません。一方で、nova-scheduler がやっている事は同じで、単に条件に合う nova-compute を選択しているだけです。このため、nova-scheduler は nova-compute の選択のみ行い、VM 作成・移動処理は内部的に nova-conductor が受け持つ事になりました。

そのため、まず Havana で nova-scheduler に汎用的な nova-compute 割当処理が実装されました。

* [Change scheduler from proxy to queryable entity](https://blueprints.launchpad.net/nova/+spec/query-scheduler)

そして、Juno でようやく VM 作成が nova-api⇒nova-conductor⇒nova-compute の流れになりました。nova-scheduler は nova-conductor から呼び出しという形になっています。

* [Stop casting run_instance in the scheduler, query the scheduler instead](https://blueprints.launchpad.net/nova/+spec/remove-cast-to-schedule-run-instance)
* nova-api⇒nova-conductor： `248-539;ComputeTaskManager.build_instance`
* nova-conductor から nova-scheduler の呼び出し： `270-449;SchedulerManager.select_destination`

nova-scheduler が選択した nova-compute に、nova-conductor から処理が転送されます。

* `535-3743;ComputeManager.build_and_run_instance`

### ネットワーク準備処理の並列化

nova-compute における VM 作成処理は、従来以下の順番で行われていました。

1. ネットワーク準備
2. 仮想ディスク準備
3. VM 起動処理

しかし、Neutron の処理が遅延するなど 1. に時間がかかった場合、VM 作成時間が長くなる事になります。特に 2. はベースイメージのキャッシュがない場合、Glance からのイメージファイル取得など長い時間がかかるケースがあります。
そこで、Havana で 1. を別スレッドで行う機能が実装されました。

* [Allocate networks in the background while building instances](https://blueprints.launchpad.net/nova/+spec/async-network-alloc)
* `745;nova.compute.manager.ComputeManager._allocate_network_async`

これにより、時間のかかる 1. と 2. が並行して処理されます。

### VM　状態の監視

処理の終盤、どこから呼び出されたのかよく分からない処理が nova-compute_3 で実行されています。

* `2802-2996;nova.virt.driver.ComputeDriver.emit_event`

現在の Libvirt ドライバは、Libvirt 上の VM の状態を監視する専用スレッドを nova-compute 起動直後に生成します。

Nova をはじめとする OpenStack は基本的に Eventlet のグリーンスレッドを使用していますが、この Libvirt 監視スレッドは珍しいことに Linux/Glibc のネイティブスレッドを使用しています。グリーンスレッドは(昔懐かしい) non-preemptive scheduling である為、１スレッドが処理を実行している間は他のスレッドの処理が止まり、実行中のスレッドで特定の処理が実行されない限り次のスレッドに処理が移りません。もし Libvirt 監視スレッドがグリーンスレッドだと、他のスレッドの処理中の Libvirt イベントを見逃してしまうか応答が遅くなる為、Libvirt 監視スレッドは preemptive scheduling なネイティブスレッドを使用しています。

### Nova外部のイベントの反映

従来、nova-compute は1分ごとに行う定期処理の１つとして、ネットワーク情報の更新を行っていました。この際、nova-compute から Neutron にネットワーク情報の問合せを行い、結果を Nova の DB 内にキャッシュしていました。
これでは、ポートへのフローティング IP 付与など、Neutron 側で実施された変更が Nova 側の DB に反映されるまで、最大１分かかってしまいます。これを避けるため、Neutron 側での変更を Nova が受け取る為の API が Icehouse で出来ました。

* [Admin event callback API](https://blueprints.launchpad.net/nova/+spec/admin-event-callback-api)
* `3396-3418;外部イベント反映`

### まとめ

いくつかシーケンス図上のトピックを拾ってみました。
シーケンス図を見ると、VM 作成要求が多数のスレッドやプログラムが連動して処理されている事がよく解ります。
今後もこうしたシーケンス図を作成していきたいと思います。

