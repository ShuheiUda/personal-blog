---
title: "古い OS のまま放置されている Active Directory 環境を見直そう"
emoji: "🛡️"
type: "tech"
topics:
  - "defender"
  - "identity"
  - "activedirectory"
  - "microsoft"
published: true
published_at: "2026-12-01 00:00"
publication_name: "microsoft"
---

## はじめに / アドベント カレンダーの企画趣旨

昨年に引き続き、今年も Active Directory のセキュリティに特化したアドベント カレンダーを企画することにしました。

https://qiita.com/advent-calendar/2026/active-directory-security

昨年は思いのほか多くの方にご参加・ご覧いただき、無事 25 日間を完走することができました。改めて、ご参加・ご協力いただいた皆様ありがとうございました。今見返しても有用な記事が多いと思いますので、まだご覧になっていない方は昨年分も是非ご覧ください。

https://qiita.com/advent-calendar/2025/active-directory-security

さて一年前を振り返ると、2025 年は大規模なランサムウェア被害のニュースをうけて、各社でセキュリティ対策が叫ばれていたように記憶しています。

一方で、2026 年は秋頃から連日のように大規模な情報漏洩やセキュリティ インシデントのニュースが続いていて、インフラ管理者の皆さんも対応に追われているのではないでしょうか。昨今では [ARTEX](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/) に代表される AI を活用した攻撃に伴い、インターネットに面した機器が狙われることも増えてきています。そのため、外部公開されている資産の棚卸しやセキュリティ対策 (EASM や WAF の導入など) にフォーカスされている方も多いかもしれませんが、インフラ好きなセキュリティ屋さんとしては初期侵入後の被害拡大を防ぐためにも引き続き AD や Entra 等のセキュリティ対策も忘れずに検討・実施をいただきたいなと思う今日この頃です。

ということで前置きはこのくらいにして、初日の今日は **古い OS のまま放置されている AD** が残っていないか確認して、きちんとアップデートしませんか？という軽めのトピックからアドベント カレンダーを始めていければと思います。

## 皆さんの AD、いつから使っていますか？

いきなりですが、皆さんの管理されている (あるいは身近にある) AD のドメイン コントローラーの OS は何でしょうか。そして、どのようなフォレスト構成で、どこに何台構築され、誰が管理しているか即答できますか。

AD は一度構築してしまえば大きなトラブルもなく動き続けてくれることが多い、良くも悪くも "枯れた" 製品です。その結果として、

- そもそも AD が残っているかどうかすら分かっていない
- たまにメンテナンスはしているつもりだが、Windows Update をあてたのは半年前
- 構築当時の OS のまま、AD がリプレースされずに動き続けている
- ハードウェアの保守切れに伴って P2V はしたものの、OS は古いまま
- P2V から数年後に V2C して、クラウド上で延命させ続けている
- 本社の AD は更新したが、子会社や海外拠点・工場などの AD は古いまま残っている
- etc...

といった状況は、今も少なからず残っているのではないでしょうか。(セキュリティ対策に力を入れている会社さんではほぼ見かけませんが、それでもお仕事柄 2008 / 2012 系を見聞きする機会がチラホラあります…。)

以下に改めて AD が動作する OS とサポート期限をまとめますが、一般的な Windows Server に加えて、一時期中小企業向けにリリースされていた比較的安価な Small Business Server (SBS) や Essentials エディションなどが中小企業や小規模な拠点内で DC として使われていることがありうるので要注意です。

| OS / 参考リンク | 延長サポート終了日 | 備考 |
|---|---|---|
| Windows Server [2003](https://learn.microsoft.com/ja-jp/lifecycle/products/windows-server-2003-) / [2003 R2](https://learn.microsoft.com/ja-jp/lifecycle/products/windows-server-2003-r2) | $\textcolor{red}{\textbf{2015/07/14}}$ | |
| Windows Small Business Server [2003](https://learn.microsoft.com/ja-jp/lifecycle/products/microsoft-windows-small-business-server-2003) / [2003 R2](https://learn.microsoft.com/ja-jp/lifecycle/products/microsoft-windows-small-business-server-2003-r2-) | $\textcolor{red}{\textbf{2016/04/12}}$ | |
| Windows Server [2008](https://learn.microsoft.com/ja-jp/lifecycle/products/windows-server-2008) / [2008 R2](https://learn.microsoft.com/ja-jp/lifecycle/products/windows-server-2008-r2) | $\textcolor{red}{\textbf{2020/01/14}}$ | ESU も 2023/01/10 で終了済み (Azure 上のみ 1 年延長され 2024/01/09 まで) |
| Windows Small Business Server [2008](https://learn.microsoft.com/ja-jp/lifecycle/products/windows-small-business-server-2008) / [2011](https://learn.microsoft.com/ja-jp/lifecycle/products/windows-small-business-server-2011) | $\textcolor{red}{\textbf{2020/01/14}}$ | |
| Windows Essential Business Server [2008](https://learn.microsoft.com/ja-jp/lifecycle/products/windows-essential-business-server-2008) | $\textcolor{red}{\textbf{2020/01/14}}$ | |
| Windows Server [2012](https://learn.microsoft.com/ja-jp/lifecycle/products/windows-server-2012) / [2012 R2](https://learn.microsoft.com/ja-jp/lifecycle/products/windows-server-2012-r2) (Essentials / Foundation 含む) | $\textcolor{red}{\textbf{2023/10/10}}$ | ESU (Standard / Datacenter のみ対象) も 2026/10/13 で終了済み |
| Windows Server [2016](https://learn.microsoft.com/ja-jp/lifecycle/products/windows-server-2016) (Essentials 含む) | $\textcolor{orange}{\textbf{2027/01/12}}$ | ESU は Standard / Datacenter のみ対象 |
| Windows Server [2019](https://learn.microsoft.com/ja-jp/lifecycle/products/windows-server-2019) | 2029/01/09 | |
| Windows Server [2022](https://learn.microsoft.com/ja-jp/lifecycle/products/windows-server-2022) | 2031/10/14 | |
| Windows Server [2025](https://learn.microsoft.com/ja-jp/lifecycle/products/windows-server-2025) | 2034/11/14 | |

特に今年は **Windows Server 2012 / 2012 R2 の ESU (拡張セキュリティ更新プログラム) が 2026 年 10 月で終了**し、さらに **Windows Server 2016 も 2027 年 1 月に延長サポートが終了**します。つまり、来年 1 月以降は「2016 以前の OS で動いている AD」はすべて、ESU を購入していない限りはセキュリティ更新プログラムが提供されない状態になります。対応漏れの無いよう何卒ご注意ください。

なお、2012 / 2012 R2 までは「Azure に移行すれば ESU が無償で提供される」という選択肢がありましたが、Windows Server 2016 の ESU は Azure 上でも有償となり、以下の通り Azure VM へ移行するだけでは無償で延命できなくなっている点に注意が必要です。また、Windows Server 2016 Essentials は ESU の対象外のため、Standard / Datacenter へのエディション変更か、移行が必要になります。

> Customers who migrate workloads to Azure will have access to ESUs for Windows Server 2012 and 2012 R2 for three years after the End of Support dates for no additional charge above the cost of running the virtual machine. [...] Windows Server 2016 ESUs aren't included in this benefit and are a paid offering in Azure.
>
> (意訳)
> ワークロードを Azure に移行したお客様は、Windows Server 2012 および 2012 R2 の ESU を、サポート終了日から 3 年間、仮想マシンの実行コスト以外の追加料金なしで利用できます。(中略) Windows Server 2016 の ESU はこの特典の対象外であり、Azure 上でも有償で提供されます。
>
> 参考: [Lifecycle FAQ - Extended Security Updates - Pricing / On Azure](https://learn.microsoft.com/en-us/lifecycle/faq/extended-security-updates#on-azure)
>
> ※ 2026/12/01 時点では、日本語版のページにはまだ Windows Server 2016 に関する記載が反映されていないため、英語版を参照ください。

AD はドメイン内のすべてのユーザーやコンピューターの認証情報を握っている、最も守るべき資産 (いわゆる Tier 0) です。サポートが切れた状態で使っていて、万が一にもセキュリティ インシデントが発生してしまったら洒落になりませんし、経営層や顧客に対して「サポートが切れた OS を使っていました」なんて後から言えないですよね…。(経営層がその事実を知っていたうえでなお移行コストを捻出してくれないという事も多々あるでしょうが…。)

あと、AD のセキュリティは最も弱い DC に足を引っ張られがちです。古い DC が残っているとドメインやフォレストの機能レベルが上げられず、機能レベルに依存するセキュリティ機能 (e.g. Windows LAPS のパスワード暗号化) が使えない場合があります。サポートが切れた古い DC が 1 台残っていることで、フォレスト全体のセキュリティ対策が遅れる可能性があるという点も忘れずに意識しておきましょう。

## 1. Azure Arc を活用して延命しつつ、移行の準備を

「古いのは分かっているけど、すぐにリプレースする予算も人手もない…」という方に選択肢の一つとして知っておいていただきたいのが、[Azure Arc](https://azure.microsoft.com/ja-jp/products/azure-arc) を活用したライセンスの選択肢です。Arc に接続したサーバーでは、以下の 2 種類のライセンスを Azure のサブスクリプション経由で従量課金 (PAYG / Pay-as-you-go) で利用できます。

### 1-1. Windows Server 2016 の ESU

Windows Server 2016 の ESU は、Azure Arc 経由で以下のような流れで設定を行い、月額課金で購入・適用できることになっています。(SA や SPLA であることが要件になっていたりもするようなので、詳細はドキュメントをご確認ください。)

- Azure サブスクリプションを用意
- オンプレミス等 Azure 外の Windows Server に Azure Connected Machine エージェントをインストールして、Azure 環境へ接続
- Azure Arc の ESU のメニューからコア数などを指定して ESU ライセンスのリソースを作成し、Arc 対応サーバーと紐付けて有効化

[![Windows Server 2016 の ESU ライセンス設定画面](/images/active-directory-security-advent-calendar-2026-1/1.png)](/images/active-directory-security-advent-calendar-2026-1/1.png)

参考: [Extended Security Updates の提供を準備する (Windows Server 2016)](https://learn.microsoft.com/ja-jp/azure/azure-arc/servers/prepare-extended-security-updates?tabs=windows-server-2016)

ただし、ESU はあくまでも**移行までの時間を稼ぐための一時的な措置**です。ESU を購入して安心するのではなく、その間に予算や工数を確保して、確実に移行を進めましょう。

### 1-2. Windows Server 2025 の Pay-as-you-go ライセンス

ESU での延命に加えて、新しい OS への切り替えにあたっては、Azure Arc 経由の Windows Server 2025 Pay-as-you-go ライセンスも選択肢になります。永続ライセンスを購入する代わりに、コア数に応じて使った分だけを毎月 Azure の課金として支払う形で OS のライセンスにかかる初期投資を押さえつつ新しい DC を立てられるので、予算の都合でリプレースが先送りになっている場合には検討してみてください。(ただし、コア数が多い環境だと割高になるので、永続ライセンスの方が適する場合も多いです。あくまでもコア数の少ない小規模環境や、短期間しか運用しない場合の選択肢かなと思います。)

[![Windows Server 2025 のライセンス選択画面](/images/active-directory-security-advent-calendar-2026-1/2.png)](/images/active-directory-security-advent-calendar-2026-1/2.png)

参考: [Azure Arc を使用して Windows Server の従量課金制を構成する](https://learn.microsoft.com/ja-jp/windows-server/get-started/windows-server-pay-as-you-go)

なお、DC を Azure Arc に接続すると、Azure 側から DC を操作できる管理経路ができます。Azure Arc のリソースを配置するサブスクリプションやリソース グループ、それらに対する RBAC での権限管理なども十分留意するようにしてください。

## 2. Microsoft Defender for Identity を導入しよう

昨年の記事でもご紹介しましたが、AD のセキュリティ対策を考える上で [Microsoft Defender for Identity (MDI)](https://www.microsoft.com/ja-jp/security/business/siem-and-xdr/microsoft-defender-for-identity) は外せません。

https://zenn.dev/microsoft/articles/active-directory-security-advent-calendar-2025-1

DC のほか ADFS や ADCS、Entra Connect のサーバーに対してセンサーを導入するだけで、認証関連のログやトラフィックをクラウド側で分析して不審な振る舞いを検知してくれるので、十分な管理がなされていない放置された AD にまず監視やアラートの仕組みを入れる手段として有効です。また、[セキュリティ態勢評価](https://learn.microsoft.com/ja-jp/defender-for-identity/security-assessment)の機能で AD の脆弱な設定を洗い出してくれるので、AD のセキュリティ対策をどこから手を付けていけば良いか分からないという方にもおすすめです。

ちなみに MDI センサーは Windows Server 2012 / 2012 R2 / 2016 の DC でも動作します。現在は v2 と v3 の新旧 2 種類のセンサー (エージェント) が提供されていますが、Windows Server 2016 以前をご利用の場合には v2 センサーを明示的にインストールして使うことになります。

> 延長サポート終了後も、Windows Server 2016のセンサーは引き続きDefender for Identityに報告し、センサーのアップデートを受け取ります。 ただし、オペレーティングシステムの機能に依存する一部の機能は利用できない場合があります。
> Windows Server 2012およびWindows Server 2012 R2 は、2023 年 10 月 10 日に延長サポート終了に達しました。 これらのオペレーティング システムで実行されているセンサーは引き続き Defender for Identity に報告され、センサーの更新プログラムを受け取りますが、オペレーティング システムの機能に依存する一部の機能が利用できない場合があります。
>
> 参考: [Microsoft Defender for Identity センサー v2.x の前提条件 - 従来のオペレーティング システム](https://learn.microsoft.com/ja-jp/defender-for-identity/deploy/prerequisites-sensor-version-2#legacy-operating-systems)

一方で、Windows Server 2019 以降の OS を利用している場合には、MDE と統合された v3 センサーが自動でアクティブ化できるようになっていて、MDI 導入にかかる負担が大幅に軽減されています。また MC1484018 で通知も出ていますが、2026 年 10 月下旬からは段階的に MDE が導入済みの AD 系のサーバーに対して MDI の v3 センサーが有効になっていく予定です。そのため、今後は Microsoft 365 E5 などの MDI を含んだライセンスを持っていて、MDE が入っているサーバーでは MDI も暗黙的に動作するようになっていくと思われますので、M365 / Security 管理者の皆様はご認識いただけたらと思います。

> **自動センサー v3.x のアクティベーション** が有効な場合、Microsoft Defender は、Microsoft Defender for Endpoint にオンボードする対象ドメインコントローラー、AD FS、AD CS、または Microsoft Entra Connect サーバーでセンサー v3.x を自動的に有効化します。 サーバーはWindows Server 2019以降のものでなければなりません。
>
> 参考: [Microsoft Defender for Identityセンサーv3.xを有効化してください - 自動センサー作動をオンにしてください](https://learn.microsoft.com/ja-jp/defender-for-identity/deploy/activate-sensor#turn-on-automatic-sensor-activation)

> 30日間の通知期間を過ぎると、**自動センサー v3.x のアクティベーション** および **自動Windows監査構成** は、現在 **オフ** に設定されている設定を含め、非常に段階的なロールアウトを通じて、デフォルトで有効になります。
>
> 参考: [新機能 | Microsoft Defender for Identity - 既存顧客向けの自動センサーv3.xアクティベーションとWindows監査](https://learn.microsoft.com/ja-jp/defender-for-identity/whats-new#automatic-sensor-v3x-activation-and-windows-auditing-for-existing-customers)

## (追記) 古い Windows Server から移行、アップグレードする際の考慮事項

DC を古い Windows Server から移行したり、アップグレードするにあたっては、様々考慮が必要な点があります。そうした考慮事項については、マイクロソフトのサポート チームのブログで詳しく紹介されていますので、以下の情報もぜひ併せてご参照いただけたらと思います。

- [Windows Server 2012 、 2012 R2 からの移行、アップグレードにあたって考慮事項等まとめ](https://jpwinsup.github.io/blog/2023/04/27/ActiveDirectory/PromotionAndDemotion/2012-migration-summary/)
- [Windows Server 2016 からの Active Directory 移行、アップグレードにあたっての考慮事項](https://jpwinsup.github.io/blog/2026/08/05/ActiveDirectory/PromotionAndDemotion/windows-server-2016-ad-migration-considerations/)


---

ということで、Active Directory Security Advent Calendar 2026 - Day 1 は以上です。

去年も同じような事を書いた気がしますが、12/25 まで無事にアドベント カレンダーを完走できるよう盛り上げていければと思いますので、どうぞ皆様お気軽にご参加いただけたらと思います ＆ SNS 等での拡散よろしくお願いします。
