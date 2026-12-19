# Quarkusの使用状況分析

## Quarkusが使用状況分析を収集する理由は何ですか？

使用状況分析（テレメトリ収集）は、Quarkusチームやコントリビューターにとって、どのオペレーティングシステム、Javaバージョン、ビルドシステム、エクステンションなどが使用されているかを測定するために非常に貴重なものです。このサービスはRed Hatによって提供されており、詳細は[usage policy](/usage/policy)ページに記載されています。

## これはどのように機能するのでしょうか？

この情報を取得するために、Quarkus 3.2以降では、Quarkusを初めてdevモード（`quarkus dev`、 `mvn quarkus:dev`など）で実行したときに、匿名のビルドデータをQuarkusコミュニティに提供することに同意するかどうかを尋ねられます。

![/assets/images/usage-prompt-arrows.png](/assets/images/usage-prompt-arrows.webp)

**「Yes」** と回答すると、quarkus build を実行した際に、Quarkus がどのように利用され、普及しているかに関する利用統計を収集するために、匿名化されたデータが送信されます。

しかし、 **「No」** と回答した場合は、利用データは送信されず、再度尋ねられることもありません。

これらの匿名利用データから得られた知見は共有され、利用状況や普及度などの情報を [extensions.quarkus.io](https://extensions.quarkus.io) や [code.quarkus.io](https://code.quarkus.io) のようなサイトに統合する予定です。

## 有効化および無効化の方法

ビルド時のアナリティクスは、デフォルトでは有効ではありません。オプトインした後にビルド時のアナリティクスを無効にしたい場合や、後でデータ収集を有効にしたい場合は、次の 2 つの方法で設定できます。

### グローバルな設定

ユーザーのホームディレクトリーにある `.redhat` フォルダー内の `io.quarkus.analytics.localconfig` ファイルを編集することで、グローバル設定を手動で構成できます。

#### アナリティクス収集の有効化

```
{"disabled":false}
```

#### アナリティクス収集の無効化

```
{"disabled":true}
```

### ビルドごとの設定

`quarkus.analytics.disabled` システムプロパティーを使用して、特定のビルドに対して構成できます。

- アナリティクス収集を無効にするには、 `quarkus.analytics.disabled` を `true` に設定します。

- アナリティクス収集を有効にするには、 `quarkus.analytics.disabled` を `false` に設定します。


例えば、Maven を使用している場合、次のコマンドで 1 回の実行に対してアナリティクス収集を無効にできます。

```
./mvnw clean install -Dquarkus.analytics.disabled=true
```
