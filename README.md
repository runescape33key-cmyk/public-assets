# 公開画像
記事ごとに note/YYYY-MM-slug/ を作り、公開確認済みの PNG だけを追加します。複数の記事で使う画像は shared/ に置きます。
ファイル名は英数字、ハイフン、アンダースコアを使います。例は fig_01.png です。差し替えは別名にして過去の記事の参照を維持します。

main に対象ファイルを個別に追加して push すると GitHub Pages が更新されます。
https://runescape33key-cmyk.github.io/public-assets/ の末尾にリポジトリ内の相対パスを付けます。
例 https://runescape33key-cmyk.github.io/public-assets/note/YYYY-MM-slug/fig_01.png

公開前に画像の文字、個人情報、非公開名、メタデータ、利用権を確認してください。原稿、ログ、ZIP、認証情報を含めないでください。履歴も公開されます。
配信後は未ログインで HTTPS GET を行い、200、image/png、元画像との SHA-256 一致を確認します。
