# ジャカルタ交通ナビ v0.1

公開予定: https://jakarta.nettuthai-asia-hitoritabi.com/

## ファイル
- index.html: そのまま静的サイトとして公開できる単一ファイル
- wordpress-transit.html: WordPress のカスタムHTMLブロック用
- test-routes.cjs: Node.jsで経路探索の基本テスト

## 対応範囲
2026-12-26 に公式資料を確認。MRT 13駅、LRT Jakarta 11駅（2026年延伸）、LRT Jabodebek 18駅、空港鉄道6駅、KRL都心8駅、Transjakarta 1番の両端、SH2空港鉄道駅→Blok Mのみ。別駅の乗換位置は地図リンクで確認する設計。運行・運賃のリアルタイム情報ではありません。駅の別名・運賃・方向・乗換の確実性は継続的に確認してください。

MRTとLRT Jakartaの駅間時間は全線所要時間を駅数で按分した概算（待ち・徒歩を含まない）。空港鉄道のBNI City区間は2025年公式公表39分。他の区間は裏付けがない限り表示しません。LRT Jabodebekは全線運賃幅、SH2は資料差の範囲、空港鉄道は公表参考運賃。SH2は旅客ターミナル直行ではないため空港鉄道駅からの市内向きのみ登録。交通機関の公式資料リンクは画面下部に掲載。Grab/Gojekは手入力の料金のみ比較、料金がない時は折りたたみ。為替はFrankfurter取得成功時のみ表示。

## WordPress
固定ページにカスタムHTMLブロックを作成して wordpress-transit.html を貼り付け、全幅・タイトルなしの設定を使用。スマホのホーム画面追加案内あり（専用PWAマニフェスト・オフライン対応は次期実装）。

## テスト
`node test-routes.cjs`
