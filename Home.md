# チャットアプリ

#### 確認すべきファイル
* manifests/AndroidManifest.xml
 * アプリの属性情報
* java/jp.ac.u_tokyo.t.utdroid_chatapp/MainActivity.java
 * ロジック（メイン画面）
* java/jp.ac.u_tokyo.t.utdroid_chatapp/Message.java
 * ロジック（メッセージを格納するクラス）
* java/jp.ac.u_tokyo.t.utdroid_chatapp/MessageAdapter.java
 * ロジック（メッセージをListViewに表示するためのクラス）
* res/layout/activity_main.xml
 * 画面レイアウト（メイン画面）
* res/layout/cell_message.xml
 * 画面レイアウト（メッセージの一項目）


## ListViewの使い方
* To be written

## データ形式
* 複雑なデータ構造をプレーンテキストで表現する方法としては、JSONとXMLの2種類が広く使われている

#### JSON
* JSON（JavaScript Object Notation）とは、JavaScriptのオブジェクト表記法をベースとしたデータ記述言語
 * 長所：XMLに比べてオーバーヘッドが少なく、データサイズを抑えられる
 * 短所：XMLと比べると（特に改行やタブを省いた時に）可読性が低い
* 例
```
[
    {
        "sweet": "KitKat",
        "version": [
            4.4
        ]
    },
    {
        "sweet": "Lollipop",
        "version": [
            5.0,
            5.1
        ]
    },
    {
        "sweet": "Marshmallow",
        "version": [
            6.0
        ]
    }
]
```

#### XML
* XML（Extensible Markup Language）は、タグを用いたマークアップ言語のベースとなる言語仕様
 * 長所：JSONと比べるとタグに名前をつけられる分だけ可読性が高い
 * 短所：JSONに比べてオーバーヘッドが多く、データサイズが大きくなりがち
* 例
```
<sweets>
    <sweet name="KitKat">
        <version>
            4.4
        </version>
    </sweet>
    <sweet name="Lollipop">
        <version>
            5.0
        </version>
        <version>
            5.1
        </version>
    </sweet>
    <sweet name="Marshmallow">
        <version>
            6.0
        </version>
    </sweet>
</sweets>
```