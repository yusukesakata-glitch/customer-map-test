# customer-map-test

顧客マップのテスト用リポジトリです。中身はサンプルデータのみです。

## MEO版について

このリポジトリは customer-map-test のコピーに、MEO（Googleビジネスプロフィール）判定レイヤーを追加した専用版です。

- ヘッダーの「MEO」ボタンをONにするとMEOモードになります。通常モードでは従来どおりの表示です。
- 判定データは `meo.json` に持ちます（`entries`: name / address / r_code / prospect_id / status / checked_at / reviews / rating / maps_url / tel / rep_name / note）。
  - status: A=マップ未登録（赤ピン）、B=オーナー未登録（オレンジピン）、C=オーナー登録済み（緑ピン）。未調査は通常色のまま。
  - 照合は r_code 最優先、見込み客は prospect_id、次に店名＋住所（NFKC正規化して比較）です。
- MEOパネルに A/B/C/未調査の件数と判定済みリストが表示され、タップで詳細（マップURL・メモ等）が見えます。
