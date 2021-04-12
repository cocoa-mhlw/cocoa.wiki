COCOAでは多言語対応に[Multilingual App Toolkit](https://docs.microsoft.com/en-us/windows/uwp/design/globalizing/use-mat)を利用しています。

変更にはあらかじめVisual Studio 2019と[Multilingual App Toolkit（MAT）](https://marketplace.visualstudio.com/items?itemName=MultilingualAppToolkit.MultilingualAppToolkit-18308)をインストールしておくと便利です。

MATはVisual Studio 2019に対応しています。 **macOSその他のプラットフォーム向けのMATはありません。**
MATがなくてもリソースの変更はできますが、すべての`.xlf`ファイルに同じエントリを追加するのは大変なのでお勧めしません。

## 文字列リソースの追加
アプリ内で利用する文字列リソースを追加する手順は次の通りです。

 1. `Covid19Radar/Resources/AppResources.resx` を開いて文字列リソースを追加します。

```
  <data name="HomePageHeader2Description" xml:space="preserve">
    <value>Help protect your family and friends by anonymously registering test results.</value>
    <comment>周りの人達を守るために匿名での陽性登録へのご協力をお願いいたします。</comment>
  </data>
```

 * `data`要素の属性`name`は、文字列リソースを特定する一意な名前。重複する名前は設定しない
 * `value`要素は、デフォルトの文字列リソース。COCOAのデフォルト言語は英語（en）
 * `comment`要素は、リソースに関係するコメント。アプリの挙動に影響しない。COCOAでは翻訳を対照する都合上、日本語リソースの文字列を指定する場合がある

 2. 追加後、プロジェクトをビルドすると、MATは`Covid19Radar/MultilingualResources`以下の`.xlf`ファイルにリソースを追加します。

 3. 次のファイルをそれぞれ開いて、追加した言語を翻訳します（英語に関しては翻訳の必要はありません）。

 * `Covid19Radar.en.xlf`（英語）
 * `Covid19Radar.ja.xlf`（日本語）
 * `Covid19Radar.zh-Hans.xlf`（中国語）

**翻訳後、`target` 要素の属性 `state` を `new` から `translated` に変更して保存します。**

```
        <trans-unit id="HomePageHeader2Description" translate="yes" xml:space="preserve">
          <source>Help protect your family and friends by anonymously registering test results.</source>
          <target state="translated">Help protect your family and friends by anonymously registering test results.</target>
          <note from="MultilingualBuild" annotates="source" priority="2">周りの人達を守るために匿名での陽性登録へのご協力をお願いいたします。</note>
        </trans-unit>
```

 4. 変更後、プロジェクトをビルドすると、MATは`Covid19Radar/Resources`以下の`.resx`ファイルを更新します。対応する`AppResources`ファイルに翻訳済の文字列が追加されていることを確認してください。

 * `AppResources.en.resx`（英語）
 * `AppResources.ja.resx`（日本語）
 * `AppResources.zh-Hans.resx`（中国語）

## 文字列リソースの変更
アプリ内で利用する文字列リソースを変更する手順は次の通りです。

 1. `Covid19Radar/MultilingualResources`以下の`.xlf`ファイルを開いて内容を変更します。
 2. 変更後、プロジェクトをビルドすると、MATは`Covid19Radar/Resources`以下の`.resx`ファイルを更新します。対応する`AppResources`ファイルに変更した文字列が追加されていることを確認してください。

なお、文字列リソースの修正ではなく意味そのものが変わる場合は、文字列リソースを一度削除した上で、新しく文字列リソースを追加してください。
