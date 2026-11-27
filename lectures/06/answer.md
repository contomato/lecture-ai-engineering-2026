# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_glossary
- STEP 2 の [tool call]： glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]： aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：すごく簡単に外部アクセスができるようになってしまい、教材にあるように信頼できるのかの確認や、外部ツールでの問題や利用規約の更新がないか監視するシステムがあったほうが良いなと思った。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：普段使用している Claude code での設定方法を検索
- 結果：CLIから登録可能（claude mcp add xx）、ローカルリモートに依らない。ローカルのプロジェクト単位、ユーザー単位、リモートを含むチーム単位で設定可能。http などを指定する場合は type: http の設定が必要、ない場合は stdio サーバーとなる。また、このローカル stdio サーバーの書き方は今回のローカルサーバーとほぼ同一。
- 気づき・疑問：意識的に mcp サーバーを利用したことはなかったが、デスクトップ版の claude ではドキュメント作成、Chrome 拡張、visualize などデフォルトで内蔵されているものをいくつも使用していたことを知った。また、チーム内でのスキルの共有などもう少し賢くできそうだと思った。
