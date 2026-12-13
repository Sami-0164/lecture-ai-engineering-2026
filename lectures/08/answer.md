# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：
    - STEP1: 合格
    - STEP2: 不合格
    - STEP3: 合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：STEP2では、runの結果でがpass_rate、citation_rate、expected_lecture_rateがいずれも0となっていた（STEP1と3ではいずれも1）。STEP2のトレースを見たところ、search_materialsは問題なく呼び出し、結果をコンテクストに投入できていたので、アウトプットのところで決まった形式で出典を示せなくなっていたことが不合格になった原因であると分かった。
- 気づき・疑問：pythonでのゲートの設計方法や、それをmlflowで取り扱うためのやり方はよく分からなかったので、宿題を通してもう少し理解を深めたい。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：gate.pyその他のファイルを書き換え、出典に書いたページが、検索で取得したページに含まれるかを確かめるルールを足した。具体的に書き換えた内容は以下のとおり：
    - gate.py：
        - CHECK_NAMESに表示に使う名前（出典のページ）を追加。
        - check_answerのcitedをcited_pagesとcited_lecturesとし、CITATIONから、cited_pageには引用したlectureとpageを、cited_lecturesにはlectureを、それぞれ抜き出して保持する形に書き換え。
        - その上で、check_answerにcitation_matches_retrievedとして、cited_pagesがrun_caseでつくられるretrievedの中に含まれるかを検証する内容を追加。
    - lec08_gate.json：ゲート設定として、citation_matches_retrievedを追加。
- 結果：退行判定されることなく、出典のページの一致をテストに加えることができた。また、出典のページの一致について、テスト内容として加えられていることが、mlflowの画面でも確認できた。
- 気づき・疑問：gateがどのように設定され、mlflowに追加されているのかのプロセスについて、少し理解することができた。
