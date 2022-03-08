COCOAが使用しているOSSのライセンス情報はリポジトリのルートにある`COPYRIGHT_THIRD_PARTY_SOFTWARE_NOTICES.md`に集約する。

ライセンスに更新があった場合、ファイル`COPYRIGHT_THIRD_PARTY_SOFTWARE_NOTICES.md`をHTMLに変換したものを`license.html`として、プラットフォームそれぞれ次の場所に配置する。

 * Android
   * `/Covid19Radar/Covid19Radar.Android/Assets` ディレクトリ
 * iOS
   * `Covid19Radar/Covid19Radar.iOS/Resources` ディレクトリ 

現状、ライセンスファイルの変換はGitHub Flavorであればよく、手動で行っている。これはライセンスの変更が週一程度の頻度では起こらないと考えているため。頻繁に発生するようであれば（それは開発工程を考え直した上で）、CIでの変換を検討する。

v1.2.6で、OSSのライセンス情報をWeb参照からアプリに内包するよう変更した。  
WebにホスティングしているHTMLはv1.2.5以前のために今後も残すが、更新はしない。