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

![ここで息抜きに可愛いフリー画像を投下](https://www.bing.com/images/search?view=detailV2&ccid=gqD2OYyR&id=706E93378CE2718C3F2368C068903921CB030297&thid=OIP.gqD2OYyRU693GhTSUhyusAHaEi&mediaurl=https%3a%2f%2fth.bing.com%2fth%2fid%2fR82a0f6398c9153af771a14d2521caeb0%3frik%3dlwIDyyE5kGjAaA%26riu%3dhttp%253a%252f%252fwww.wanpug.com%252fillust%252fillust2618.png%26ehk%3d9UrZR2bWh8maJupRCRlKaSHnQejbzWsbtjqW8ELQ0DE%253d%26risl%3d%26pid%3dImgRaw&exph=762&expw=1243&q=%e3%81%8b%e3%82%8f%e3%81%84%e3%81%84+%e3%83%95%e3%83%aa%e3%83%bc%e7%94%bb%e5%83%8f&simid=608005212715226023&ck=581845BD4B856D6CA6C3BEDDB4A34AB9&selectedIndex=104&FORM=IRPRST&ajaxhist=0)


