# Welcome to the AtCoder wiki!
Atcorderのwikiです(ちなみにwiki初挑戦)
取り敢えずぼちぼち更新なのです(´・ω・`)
間違っているところあれば、教えて下さい!スマホで直します。
## APG4b
1. EX-1
https://github.com/nekoshark02/AtCoder/blob/main/1-APG4b_B-1.01.cpp

Atcorderのホームページで詳しく確認してもらえば分かりやすいですが、備忘録として自分のミスったとこなどを確認しておきます

* まず、<bits/stdc++.h>について、普段なら<studio.h>だったか(うろ覚え)を使うんですが、Atcorderの場合、こっち使うほうが楽です。色々入ってるライブラリらしいんで。
* あとendlのl(エル)は1(いち)じゃないです。自分はずっと1だと思ってて、CAを大量に出しました。これは大事だと思う(´・ω・`)

2.EX-2
https://github.com/nekoshark02/AtCoder/blob/main/2-APG4b_C-1.02.cpp

* エラーの修正の練習問題です。エラーメッセージの見方はAtcoderでも載っていましたが、ここでも簡単に書いておきます

./Main.cpp:5:11: warning: missing terminating " character

このエラーメッセージはmain分のC++プログラムの5行目、11文字目に問題があるということを表しています（間違ってなければ）
具体的なエラーの内容についてはwarningの後に記載されている missing terminating " character　という文です。これは"が足りないということです

エラーの修正はとても大事だと思います...でもエラーメッセージがあてにならないこともあります。個人的には、エラーメッセージのうちの./Main.cpp:5:11:の部分を見て、その行か、前後の文を確認しています（;忘れだと、その次の行にエラーが出るので）

3.EX-3
https://github.com/nekoshark02/AtCoder/blob/main/3-APG4b_D-1.03.cpp

* 四則混合計算の問題です。まあ初期のコンピュータといえば計算って感じがしますね。特に注意する点もありませんが、和差積商のそれぞれの記号を覚えることが必要かと。

4.EX-4
https://github.com/nekoshark02/AtCoder/blob/main/4-APG4b_E-1.04.cpp

* 関数です。型はint,float,boolなど色々ありますが、関数は処理をまとめたパッケージ的な感じです。自分で作ることもできます。関数を使うとスッキリするのとスパゲッティを減らせるんかなと思います。あと同じ文(main文とか)の中だったら何回も繰り返し使えるということらしいです

型名　変数(引数)




