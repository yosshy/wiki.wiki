今年は、国内のイベントで他の方の OpenStack に関する講演を聞く機会が何度かありました。講演内容はともかく、困った事に OpenStack の始まりについて間違った説明をしているものが幾つかありました。そこで、「OpenStack はどうスタートしたのか」について、改めて振り返ってみたいと思います。

## Nova の始まり

NASA は 2008年に IT インフラクラウド「Nebula」の構築をスタートしました[1]。当初、NASA は Nebula に AWS クローンの OSS「Eucalyptus 」を使うつもりでしたが、Eucalyptus が NASA の要求するスケーラビリティを実現できなかった事、Eucalyptus の開発体制がオープンでなかった事から、NASA は Eucalyptus の使用を断念します[2]。そこで、NASA が Python というプログラミング言語で Eucalyptus の代わりとなる IaaS 基盤を独自開発し、「Nova」と命名しました。英語でNova は新星を意味しますので、如何にも NASA らしいネーミングと言えます。

このような生い立ちの Nova は当初、Eucalyptus と同様の Amazon EC2 互換の REST API を持つオールインワンの IaaS 基盤を目指していました。よって、当時 Nova の基本的な操作には Eucalyptus のクライアントツール「euca2ools」を使っていました。ただ、EC2 互換 API では、Nova の機能追加に伴う REST API の拡張を柔軟に行う事が難しかったため、Nova は OpenStack スタート後、少なくとも Bexar リリースの時点で既に独自の REST API を実装し、その後標準 API としていきました。

余談ですが、当初 Nova は AWS S3 互換 API を使用するシンプルなオブジェクトストレージを独自実装して使用していました。認証機能も無いストレージソフトウェアですが、今でも nova/cmd/objectstore.py としてひっそりと Nova のソースコードに含まれています。

## Swift の始まり

NASA が Nova を開発していた頃、米国の大手ホスティング企業 Rackspace は自社のクラウドストレージサービス「Cloud Files」の基盤を Python で再実装していました[3]。元の実装についての情報は見当たりませんが、Python で開発された Cloud Files 2.0 は前バージョンより耐障害性やスケーラビリティで勝っていたようです[4]。彼らはこの Python 版 Cloud Files 基盤ソフトウェアに「Swift」と命名しました。英語で「Swift」とは「迅速な」という意味がありますが、他にも「アマツバメ」という鳥類の一種の意味もあります。このため、Swift の書籍では[鳥がデザインされていたりします](https://swiftstack.com/books/#)。

今でこそ、Swift と同様の OSS は幾つかありますが、Swift 登場当初はまだありませんでした。初のスケーラブルな OSS オブジェクトストレージ基盤となった Swift は Nova 以上の人気となり、様々な企業や CloudStack のオブジェクトストレージとして使われる事となりました。

## OpenStack の始まり

2010年5月、当時 NASA で Nebula クラウド基盤を構築していた Joshua McKenty が、「Launched Nova」というタイトルの投稿を Blog に掲載しました[5]。これにより、ほどなく Nova の存在は当時 Rackspace に勤務していた Rick Clark の知るところとなりました[6]。Rackspace は当時、Swift を OSS 化するだけでなく、Swift と同様のアプローチで Python 版の IaaS 基盤を独自に開発する予定を持っていましたが、Clark が Nova のソースコードをチェックした結果、NASA が Racksapce より３ヶ月先行しており、こちらをベースにした方が良いとの結論に達しました。

Clark は Rackspace 社内に Nova の事をメールで報告しますが、この時点で彼は NASA との協業が実現するとは思っていませんでした。しかし、当時彼の上司だった Jim Curry は 40年間 NASA で勤務し、スペースシャトルや他の宇宙船にも携わった経歴の持ち主でした。１週間後、Curry の働きかけで、NASA と Rackspace のメンバーはクラウド基盤の共同開発について話し合いを持ちました。
この結果、NASA と Rackspace は 2010 年 7 月に OSS クラウド基盤開発プロジェクト「OpenStack」設立をアナウンスします。

当時はいわゆるオープンコア戦略の結果として公開された OSS クラウド基盤が多い中、NASA と Rackspace は OpenStack を可能な限りオープンなプロジェクトにしたいと考えていました[7]。このため、プロジェクト管理に Ubuntu の開発サイトである launchpad.net を使用し、そこでソースコードやバグ報告、開発マイルストーンや個々の開発項目等をオープンに管理する事にしました。
再配布ライセンスに商利用しやすい Apache License 2.0 を選んだ事もあり、OpenStack は当時としては異例のオープンなクラウド基盤開発プロジェクトとなりました。

後は皆さんの知っている通りです。OpenStack は世界最大の OSS クラウド基盤開発プロジェクトとなり、数十のソフトウェア開発プロジェクトを擁するまでになりました。今年で５歳を迎えた OpenStack ですが、その始まりについて是非覚えておいて頂ければと思います。

1. https://open.nasa.gov/blog/nebula-nasa-and-openstack/
2. http://www.theregister.co.uk/2010/07/20/why_nasa_is_dropping_eucalyptus_from_its_nebula_cloud/
3. http://c1776742.cdn.cloudfiles.rackspacecloud.com/downloads/pdfs/CloudFilesSwiftDevelopers.pdf
4. http://www.cloudscaling.com/blog/cloud-computing/cloud-faqs-openstack-storage-swift-basics-q-a/
5. http://web.archive.org/web/20120904124727/http://www.cognition.ca/2010/05/launched-nova-apache-licensed-cloud-computing-in-python.html
6. http://www.wired.com/2012/04/openstack-3/
7. http://www.openstack.org/blog/2010/07/introducing-openstack/