# HANDOVER — field_gps_map(2026-10-27 更新)

## 🆕 v2.0.1(2026-10-27)地図データは Monapo 郡だけ

Kazさん「Monapo 地区だけでいい。Ribáue・Malema はいらない。西側は全部いらない。データを減らそう」。
- 目録から Malema〜Ribáue を外し、imagery リポジトリからも malema/・s2/ を外した(Delete_candidate に移動、git 履歴にも残る)。
  地図データは 268.7 MB → 51.1 MB(49.1 + 1.3 + 0.7)。
- imagery.js に pruneStale:目録に無い範囲のタイル・束の印・古い版の JSON を端末から消す(もう入れた端末の 210 MB を空ける)。
- e2e 194/194(Monapo の町から離れた点の表示、掃除の試験を追加)。
- 「もっと細かい画像」:無料で保存して配れるものは Sentinel-2 の 10 m が上限。細かくするなら有償(Monapo 郡の見積もり済み)か、
  Esri を使う Android アプリ。Kazさんの判断待ち。


## 🆕 v2.0.0(2026-10-24 公開。app e957986・imagery 82f5989。e2e 192/192、check_production ALL OK)

Kazさん(10/24)「この最も詳細なもの(= Monapo の印刷用地図に使った Sentinel-2 の 16 ビット雲なし合成)を地図のデフォルトに。
Google はいらない。アプリを入れたら自動で全部ダウンロードしてオフラインで使えるように。ダウンロードはバックグラウンドでも続くように」。
「UI は時間をかけて変えてよい。エージェントもたくさん動かしてよい」。

- Google マップを外した(`docs/lib/map-google.js` は Delete_candidate へ移動、config の Maps キーも外した)。地図は map-simple.js だけ。
- 地図データは field_gps_imagery の目録 `catalog.json`(範囲:monapo・malema)。範囲ごとに束(packs/*.bin)・osm.json・admin.json。
  作り方は README「地図(v2.0.0)」。ツール:tools/hq_tiles.py・osm_region.py・admin_region.py・make_catalog.py。
- 自動の取り込み:docs/lib/imagery.js の ensureAll()。Background Fetch(sw.js の backgroundfetchsuccess がほどく)→ だめならページ内。
- 地図ボタン:衛星写真/衛星写真なしの切り替え+「地図データ(自動)」の状態とバー+この辺りを保存+ファイル取り込み。
- Malema〜Ribáue の高画質版:tools/s2_hq/(Monapo の取得スクリプトを範囲指定できるようにし、MGRS タイルごとの色合わせを足したもの)。
- e2e は v2 対応済み(本番と同じ2つの配信口、ページ内・Background Fetch・圏外・続きから・切り替え)。
- タイルの継ぎ目:描き先を floor/ceil で 1px 重ねると 257px に伸びて中身がずれ、線に見えた → Math.round で接するように直した。
- 10/25 Malema〜Ribáue 高画質版を公開(9,910 枚・26 束・210.8 MB、imagery 390f78a2)。地図データ全体は約 270 MB。
  中間ファイル約 25 GB が %TEMP%\malema_s2_hq\ に残る(削除禁止ルールのため。不要なら Kazさんが消す)。
- 残り:Kazさんに Android 実機で「閉じてもダウンロードが続くか・通知が出るか」を見てもらう(台帳)。iPhone は未確認。



## 目的

Kazさんの依頼(10/21):2つのレポート(offline_gps_report.pdf / company_field_data_report.pdf)を踏まえ、
「オフラインで動いて Google マップを使い、共有しやすいサービス」を作る。JatLog・field_visit_map の経験を流用してよい。

## 今の状態(2026-10-22 v1.7.0 公開)

- 公開URL: https://mameyompo-maker.github.io/field-gps-map/ (試用は末尾に `?demo`)
- リポジトリ: https://github.com/mameyompo-maker/field-gps-map (public、Pages = main / docs)
- v1.0.0(同日の初版)からの変更(Kazさんの追加依頼、同日):
  1. 記録方式を「歩いて角を追加」に。角でボタンを押すと即1点(平均の待ちなし)。歩くだけでは点が増えない。
     1つの畑で 10 点以内が目安(Kazさん)。旧「外周を歩く」「角ごとに5秒平均」は廃止。「地図をタップ」は残す(Kazさん)。
  2. 畑の写真(1件 10 枚まで、端末で縮小して Firestore のサブコレクション `photos` へ)。
  3. 言語を ポルトガル語・英語・日本語 の3つに。
  4. 見た目を my_clothes に寄せた(白基調・角丸 20px・丸いボタン・押した感触・ダークモード)。
  5. JatLog にならった自動更新と圏外対応の強化(定期的な更新確認、記録中は更新を待つ、
     メニューに圏外の準備・未送信件数・最終同期を表示、手動の「更新を確認」)。
- v1.2.0(同日、Kazさん「一番シンプルで速く、洗練された UI/UX に。使いたい機能をそのまま使えるように見直して」):
  - 方式を選ぶ画面を廃止。種類を選ぶと即記録。「地図をタップ」は記録画面の切り替えボタン(途中で行き来できる)。
  - メニュー 9→5 項目(一覧・今すぐ送信・設定・更新確認を外す。更新確認は版数の行を押す)。設定の画面は削除。
  - 一覧は検索+グループのチップだけ。詳細のボタンは4つ(Google マップ・共有・KML・編集)、表示も絞った。
  - 保存の分類は図形に合うものだけ(区画5・線4・地点4)。線の既定は「生垣」。
  - 書き出しは KML・Excel(CSV)・ZIP(GeoJSON と写真入り)の3つ。export.js は使うときだけ読み込む。
  - スマホでは地図の +/− を出さない(ピンチで操作)。
- v1.3.0(10/22、Kazさん「圏外だときつい。先にこの辺の地図を読み込めないか。他のオフライン地図の仕組みを取り入れて」):
  - 地図ボタン →「この辺りの地図を保存(10 km 四方)」。OpenStreetMap の道・川・池・建物・地名を Overpass API で取り込み、
    端末の IndexedDB に保存して簡易地図に描く(OsmAnd・Organic Maps と同じ「データを入れて端末で描く」方式)。
  - 新しいファイル `docs/lib/offline-map.js`。描画は `docs/lib/map-simple.js` の paintBasemap。メニューに保存数を表示。
  - 衛星写真は保存しない(Google は規約で禁止、Esri は ArcGIS の有料契約、EOX は商用有償)。理由は README に。
  - 試験用に Overpass の本物の答え(Malema)を `tests/fixtures/overpass_malema.json` に置いた。通し試験 106/106。
- v1.4.0(10/22、Kazさん「半径 100 km にできないか」「衛星写真をどうにか使いたい」→ 2段構え+Sentinel-2 で決定):
  - 地図ボタンに2つ:「この辺りを保存」(10 km 四方・建物まで)と「広い範囲を保存」(200 km 四方・道/川/池/集落名)。
    200 km 四方の建物は約 33 万件で重すぎるため入れない(実測)。
  - 衛星写真:Sentinel-2(1画素 10 m、無料・商用可、出典表示)。`tools/s2_tiles.py` で Malema〜Ribáue を中心に
    200 km 四方を作り、別リポジトリ field-gps-imagery(Pages)で配る。保存時に Cache Storage `fgm-s2-v1` へ。
    簡易地図の一番下に描く(衛星写真の上では方眼・池の塗り・建物の塗りを省く)。
  - sw.js の掃除は `field-gps-map-` で始まるキャッシュだけ消すように変えた(衛星写真を消さないため)。
  - 範囲を広げるときは s2_tiles.py の CENTER/HALF_KM を変えて作り直し、imagery リポジトリへ push(アプリは変更不要)。
- 衛星写真の方針(10/22、Kazさん決定):
  - Esri World Imagery は Malema で 0.5 m(2024-09-19 WorldView-2)、Ribáue で 0.46 m(2022-10-21 GeoEye-1)。畑の境界まで見える。
    比較ページ `tools/imagery_compare.html`(Esri と Sentinel-2 を並べる。Mapbox はトークンを入れると3つ目に出る)。
  - Esri を圏外で使えるのは ArcGIS Maps SDK で作ったネイティブアプリだけ(Web アプリには保存できない)。
    → 方針:**Android アプリ(ArcGIS Maps SDK)を作る**。最初の一歩は Kazさんが ArcGIS Location Platform の
      開発者アカウントを作り、書き出し(export tiles)が無料枠で使えるか確かめること。そのあと小さな試作。
  - それまでの間は Web アプリで:v1.6.0 で手持ちの画像ファイル(GeoTIFF・KMZ)を取り込めるようにした。
- v1.7.0(10/22、Kazさん「Sentinel-2 はデフォルトから入れておいてほしい」):電波のあるときに範囲全体(9,910 枚・約 60 MB)を
  裏で自動取り込み(起動5秒後・電波が戻ったとき。続きから再開、済みは localStorage `fgm.s2.done`)。メニューに状態の行。地図削除で衛星写真を消さない。
- v1.6.0(10/22、Kazさん「いったん Web アプリでできるだけ衛星画像を読み込めるように。ファイルを作って読み込ませるなど」):
  - 地図ボタン →「ファイルを取り込む(GeoTIFF・KMZ)」。`docs/lib/user-imagery.js`、geotiff.js を `docs/vendor/` に同梱。
    512px の小片+段(ピラミッド)にして IndexedDB `fgm-user-imagery` へ。簡易地図で Sentinel-2 の上に描く。詳細は README。
  - 試験用画像は `tests/make_imagery_fixtures.py`(この PC では rasterio がアプリ制御で動かなくなったため自前で TIFF を書く)。
    **tools/s2_tiles.py も rasterio を使うので、今は動かない**(Sentinel-2 の範囲を広げるときは別の方法が要る)。
- v1.5.0(10/22、Kazさん「今日の記録の合計や、まとめて書き出す管理者モードとデータが必要」):
  - メニュー「チームの集計(管理者)」:期間ごとの合計・人ごと・日ごと・記録一覧、期間の CSV/集計 CSV/KML。
    `docs/lib/admin-stats.js`。出すかどうかは `allowedUsers/{email}.admin === true`(auth.js が読んで端末に覚える)。試用モードでは常に出る。
  - 全体の CSV にも `recorded_date`・`recorded_time`(端末の時刻帯)・`updated_by`・`updated_at` を足した。
  - Kazさんの行への `admin: true` は Claude からは書けなかった(権限付与のため自動実行が止められた)→ Kazさんが Console で足す。
- Firestore ルール:`gpsFeatures/{id}/photos` を追加してデプロイ済み。field_visit_map/firestore.rules にも同じ内容を入れて push 済み。
- 試験:通し試験 94/94(`tests/e2e_demo.py`)、翻訳 205 キー×3言語の抜け・余りなし、ルールの試験 25/25。
- 途中で見つけて直したバグ:角のボタンで「直近 2.5 秒で精度が同じ測位」が並ぶと最も古い測位を使い、
  前の角のそばの位置が入っていた。基本は最新の測位を使うように直した(`docs/lib/gps.js` の bestRecentFix)。

## Kazさんにお願いすること(台帳 #11)

0. 現場に行く前に、電波のある所で「広い範囲を保存」を1回、作業場所ごとに「この辺りを保存」(Malema 2 の圃場・コミュニティ苗畑など)。
   圏外で道・川・家・衛星写真が見えるか、実機で確かめる(衛星写真は 10 m と粗い点も見てもらう)。
1. 実機(Android)で:Google でログイン → 「新しく記録」→「区画」→ 角を歩いてボタンで記録 → 写真を付ける → 機内モードで記録 →
   電波を戻してアプリを開き、メニューで「すべて送信済み」になるか。
2. 使う人のメールアドレスが allowedUsers に入っているか(field_visit_map と共通)。
3. 管理者にする人(まず Kazさん)の allowedUsers の行に `admin`(boolean)= true を足す(README「管理者」の節)。

## 次にやること(Claude 側)

- Esri アカウントの確認結果を受けて、Android 試作(ArcGIS Maps SDK for Kotlin)に入る。
- 実機テストの結果を受けて直す。docs/ を変えたら sw.js の CACHE 版数と app.js の VERSION を上げて push(= 即本番)。

## 判明した制約・決定事項

- Google の地図タイルは端末に保存しない(利用規約)。圏外は簡易地図+保存した OpenStreetMap で補う。
- Overpass は混むと 502 や無応答がある(10/22 の取得で本家 502・予備は3分無応答→再試行で成功)。アプリは本家→予備→本家、各90秒。
- Firestore の書き込みは await しない(圏外で保存ボタンが戻らなくなる)。写真も同じ。
- アプリを閉じたままの送信(Background Sync)はできない。Firestore SDK の送信待ちはページの中にあるため。
  圏外で記録したら、電波のある所でアプリを一度開いてもらう。
- 写真は Cloud Storage ではなく Firestore に入れる(圏外の送信待ちを1か所にまとめるため。1枚 1 MiB 未満)。
- docs/ を変えたら sw.js の `CACHE` 版数を上げる。push = 即本番。
- `firestore.rules` は field_visit_map と共有。片方だけデプロイすると、もう片方のアプリのルールが消える。

---

## 自動引き継ぎ  2026-12-01 16:23   (trigger: auto)

- session: a979e644-df7f-4aab-9b78-71fc641e9c31

<analysis>
会話の流れを時系列で整理する。

1. 最初の依頼(前回の要約に含まれる): Kazさんは、4ローカリティ(Monapo-Sede、Murruto、Ituculo-Sede、Nacololo)の地図をもとに、社内の一括管理サービスを作りたいと考えている。計画を立てる前に、考えておくことの助言を求めた。手書きメモの写真あり。既存の field_gps_map は流用してよいとのこと。

2. 私が確認したこと:
   - Four_localidades_2026 の README と一覧。地図は PDF・PNG が中心。
   - Community_nursery\04_monapo_gps に KML(Export 2026-10-24 08_41.kml)と moz_admin の GeoJSON がある。
   - field_gps_map の HANDOVER(v2.0.1、Monapo 郡のみ約51MB、Firestore、public リポジトリ、GitHub Pages)。

3. 助言を返した。論点は次の10個で、最後に6つの質問を付けた。
   - 判断基準を先に決める
   - データの正本化
   - 層の定義
   - 雨季の通行
   - 投稿経路と EXIF
   - 承認
   - 貢献集計
   - 認証(アクティベーションコード)
   - セキュリティ
   - 流用範囲と段階的な進め方

4. Kazさんの回答:
   - 承認は代わりの人もできるが、まずは Kazさん1人で試す。
   - 投稿するのはアシスタント全員と技術者。一般の人は参加しない。
   - 乾燥機の置き場と買い取り場所は同じ場所がよい。とにかく候補地を出したい。
   - メッセンジャーは Facebook Messenger のこと。
   - 訂正: 「画像が消えるんじゃありません。座標が付いている写真を投稿するので、それを読み取るという話です」。座標が写し込まれた写真(GPSカメラアプリの透かし)を Gemini などで読み取る、という意味。私は EXIF が消える問題として誤解していた。
   - field_gps_map は今使っていないので、ブラッシュアップしてこれに使ってよい。
   - 画面は日本語・英語・ポルトガル語を選べるようにする。UI は「チャットログ」に合わせる。おそらく JatLog の音声入力の誤変換。

5. その後の作業:
   - plan を新しく作った(Messenger 調査、仕組み確認、計画書、通知)。
   - Messenger Platform を WebSearch と web-fetch エージェントで調べた。結果: グループチャットに対応しているという記述はない。Facebook Page と人との 1対1 だけで、人から会話を始める必要がある。Page が必要。自分の Page だけなら App Review は不要。Role のない人に使わせるには Advanced Access(App Review)と Business Verification が要る。ただし Standard Access で一般ユーザーのメッセージを受けられるかは曖昧で、要検証。
   - field_gps_map の構造を確認した。docs/lib に auth.js、admin-stats.js、i18n.js(すでに PT/EN/JA)、photos.js、store-firestore.js、imagery.js、map-simple.js など。firestore.rules は field_visit_map と共有。allowedUsers/{email}.admin(Google 認証の allowlist)。写真は Firestore に入れる(1 MiB 未満)。
   - jatlog_offline の一覧を確認した。HANDOVER で activation を grep したが、何も出なかった。

ソース URL(回答に含める): developers.facebook.com の messenger-platform overview と faq など。

次の手順: 計画書を書く。置き場所は projects/ 配下の新しいフォルダ、たとえば projects/locality_map_service/PLAN.md。または field_gps_map 内でもよい。Kazさんが質問に答えたことで、計画書作成を暗に了承したとみなす。完成したらデスクトップ通知と Discord 通知を送る。
</analysis>

<summary>
1. 依頼の内容
   - Kazさんは、4ローカリティ(01 Monapo-Sede、07 Murruto、08 Ituculo-Sede、10 Nacololo)の地図をもとに、社内の一括管理サービスを作りたい。
   - 先に計画を立てたい。前回は「計画前に考えておくこと」の助言を返し、6つの質問をした。
   - 今回 Kazさんが質問に答えたので、次は**計画書を作る段階**。
   - 手書きメモの要旨は次のとおり。
     - 層: 登録コミュニティ、コミュニティ育苗、主要道路・橋と通れる車両(トラック/バイク/トラクター)、配付位置の候補。
     - 投稿: 場所をタップして、学校・教会の名前と写真を入れる。
     - 承認: 自動申請のあと、Kazさんが承認して反映する。
     - メッセンジャー経由の申請: 「kawamurakazuhito」を付けて、座標入りの写真を上げる。
     - 読み取り: Claude Code と Gemini で自動化する。
     - 貢献: 毎日、貢献を共有する。
     - 認証: アクティベーションコードがよい。
   - 最終目的は、殻むき機・乾燥機の置き場所と種子の買い取り場所の候補を出すこと。あわせて、電化地域の把握と、集会場所(学校・教会)との交渉(施設を建てる、太陽光を置く)もある。

2. 関係する技術
   - field_gps_map
     - PWA。GitHub Pages で公開しており、リポジトリは public。
     - データは Firestore。写真も Firestore に入れる(1 MiB 未満)。
     - 地図は Sentinel-2 の 10 m 画像を自前で配り、範囲は Monapo 郡のみ(約51MB)。4ローカリティはすべてこの範囲に入る。
     - i18n はすでに PT/EN/JA に対応している。
     - 認証は Google と allowedUsers/{email}(admin フラグ)。
     - admin-stats.js でチームの集計ができる。
     - push すると即本番になる。sw.js の版数上げが必須。
     - firestore.rules は field_visit_map と共有している。片方だけデプロイすると、もう片方のルールが消える。
   - JatLog offline: アクティベーションコード方式。UI の見本にする。HANDOVER で "activation" を grep したが、ヒットしなかった。
   - Gemini API: tools/gemini_ask.py。座標を写し込んだ写真の文字(座標・看板名)を読み取る用途。
   - Facebook Messenger Platform: 調査結果は下の5に書いた。

3. 見たファイル(編集はしていない)
   - `T\Four_localidades_2026\README.md` と一覧
     - 02_maps は PDF・PNG(全体図、各ローカリティのアクセス図、白地図)。
     - 03_lists_and_tables の xlsx: Monapo_Scoring_2026.11.17、Comunidade_summary、lista_acesso_comunidades、Lista-de-Viveiros-Aprovados。
   - `T\Community_nursery\04_monapo_gps\`
     - `Export 2026-10-24 08_41.kml`
     - moz_admin0〜4、adminlines、adminpoints の GeoJSON
     - (T は `C:\Users\kazdr\OneDrive - Tokyo University of Agriculture and Technology`)
   - `projects/field_gps_map/`
     - 構成: HANDOVER.md、README.md、docs/、firebase.json、firestore.rules、tests/、tools/
     - docs/lib: admin-stats.js、auth.js、categories.js、export.js、firebase-init.js、geo.js、gps.js、i18n.js、imagery.js、map-simple.js、offline-map.js、photos.js、recorder.js、settings.js、store-firestore.js、store-local.js、user-imagery.js、zip.js
   - `projects/jatlog_offline/`: CLAUDE.md、HANDOVER.md、HANDOVER_arquivo.md、apps_script など。
   - 座標が入った xlsx があるかどうかは未確認。

4. 誤りと訂正
   - 私は「メッセンジャーで送ると写真の EXIF 座標が消える」問題として説明していた。
   - Kazさんの訂正: 「画像が消えるんじゃありません。座標が付いている写真を投稿するので、それを読み取るという話です」。
   - つまり、座標が写真に写し込まれている(GPSカメラアプリの透かし)。それを AI が画像から読み取る方式であり、計画書もこの前提で書く。

5. 調べて分かったこと
   - Messenger のグループ連携:
     - Meta の公式ドキュメントには、Messenger Platform のボットがグループチャットに参加して投稿を受け取れるという記述がない。
     - 仕組みは Facebook Page と人との 1対1 で、人から会話を始める必要がある。Page が必要。
     - 自分の Page だけなら App Review は不要。Role のない人に使わせるには、Advanced Access(App Review)と Business Verification が要る。
     - Standard Access で一般ユーザーからのメッセージを受け取れるかは曖昧で、要検証。
   - ここから考えた現実的な案は2つ。
     - 第1段階: Kazさんが Messenger のグループから写真を保存してフォルダに入れる(@メンションで気づく)。Claude Code と Gemini がまとめて読み取り、申請キューへ入れる。
     - 後の段階: 会社の Page に 1対1 で送ってもらう方式で自動化する(要検証)。
   - 出典(回答に含める):
     - https://developers.facebook.com/documentation/business-messaging/messenger-platform/overview
     - https://developers.facebook.com/documentation/business-messaging/messenger-platform/faq
     - https://developers.facebook.com/docs/workplace/bots(Workplace のボットだけがグループ権限を持つ)

6. ユーザーの発言
   - 前回: 「4つのローカルデータで地図を作っていたと思います。で、それを元にアプリケーションというか、それを一括管理できるサービス、サービスというか社内サービスですが、それを作りたいです。この写真に私のメモを書いています。先に計画を立ててから進めたいので、先に考えておくことなどを教えてください。アドバイスをお願いします。また、自家製マップについても前に試みたことがあると思うので、そのシステムをそのまま使っちゃってOKです。」
   - 今回(貼り付け1): 「私の代わりの人が承認もできますが、一旦私だけでやってみようと思います。投稿するのはアシスタント全員と技術者です。一般の人は参加しません。乾燥機の置き場とかそういうのは、乾燥機の置き場と買い取りの場所は同じがいいと思います。とにかくそういう候補地を出したいです。」
   - 今回(貼り付け2): 「メッセンジャーはFacebook Messengerのことです。画像が消えるんじゃありません。座標が付いている写真を投稿するので、それを読み取るという話です。フィールドGPSアプリはマップに足してもいいですし、っていうかそれ今使ってないので、それをブラッシュアップしてこれに使えるようにしたらいいです。画面は日本語、英語、ポルトガル語を選べるように、UIはチャットログ(JatLog と解釈)に合わせてください。」
   - 守るべき決まり:
     - 返事は日本語で、呼び方は「Kazさん」。
     - 指示されていないファイルは変更しない。
     - ファイルは削除せず、Delete_candidate へ移す。
     - 秘密情報・個人情報は git に入れない。
     - 数学記号や比喩で言葉を省かない。
     - 新しい成果物は projects/<name>/ に置く。ファイル名は英語とアンダースコア。
     - 作成物が完成したら、デスクトップ通知と Discord 通知(tools/discord_notify.py、または Discord の reply、chat_id 1532872062127833188)の両方を送る。
     - URL が出たら、回答の最後にまとめて示し、Discord にも送る。
     - 料金やプラットフォームの仕様は検索で裏取りする。
     - field_gps_map は push すると即本番になるので、計画段階では push しない。

7. 残っている作業(plan の4ステップ)
   1. Messenger の調査(完了)
   2. field_gps_map と JatLog の仕組みの確認(進行中。ほぼ完了)
      - 必要なら、JatLog のアクティベーションコードの実装場所を README で確認する。
   3. 計画書を書く。下の9に詳しく書いた。
   4. 完了通知を送る(デスクトップと Discord)。最後に wrap_up を呼ぶ。

8. 直前の作業
   - field_gps_map の docs/lib 構成と HANDOVER の認証・Firestore まわりを確認した。jatlog_offline の一覧も見た。
   - plan のステップ2が進行中。次は計画書の執筆に入る。

9. 次の一手
   - 計画書を作る。置き場所は `projects/locality_map_service/PLAN.md` などの新しいフォルダ(英語名)。plan は advance する。
   - 計画書に入れる内容:
     - 目的: 乾燥機の置き場と買い取り場所を同じ場所とし、その候補地を出す。そのための選定基準を書く。
     - 利用者: アシスタント全員と技術者。承認は当面 Kazさん1人。
     - データの層と項目: 雨季・乾季の通行、電化。
     - 段階: 0 既存データの正本化、1 見るだけの地図、2 アプリ投稿と承認、3 Messenger の写真(座標の透かし)を Gemini で読み取る、4 毎日の貢献共有と候補地の比較。
     - field_gps_map のブラッシュアップ範囲: Google 認証からアクティベーションコードへ、JatLog に合わせた UI、PT/EN/JA の切り替え、層の表示、承認キュー。
     - Messenger の制約と、その出典 URL。
     - 未確認事項: 座標入りの xlsx の有無、Messenger Standard Access の範囲、firestore.rules の共有問題。
     - Kazさんの宿題。
   - 書き終えたら、デスクトップ通知と Discord 通知を送り、wrap_up を呼ぶ。
</summary>
