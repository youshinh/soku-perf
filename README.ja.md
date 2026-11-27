# soku-perf

デスクトップ（WebView2 / Tauri / Electron）・Web SPA・CLI/バックエンド向けの **プロファイル先行・ゼロデグレ極限高速化スキル（`SKILL.md`）** です。

[English README](README.md)

## 実戦成果（[syki](https://github.com/youshinh/syki) での適用実績）

| 指標 | 最適化前 | 最適化後 | 改善 |
|---|---:|---:|---|
| コールド起動 (`coldAppReadyMs`) | 837.8 ms | **423.3 ms** | **-49.5%** |
| ウォーム起動 `app_ready`（最速） | 328.3 ms | **288.4 ms** | **300ms 切り達成** |
| `initApp()` 実行時間 | 40.9 ms | **2.0 ms** | **約 20 倍高速化** |
| クラウドドライブ検索（Google Drive・88件） | 約 1,100 ms | **< 1 ms** | **1,000 倍超高速化** |
| 機能デグレ | — | **0 件** | 実ブラウザ E2E・単体テスト全通過 |

## インストール方法

```bash
# Antigravity / Gemini グローバルスキルとして導入
git clone https://github.com/youshinh/soku-perf.git ~/.gemini/config/skills/soku-perf
```

## 4 フェーズ手順

1. **区間分解ミリ秒プロファイル**: 合計時間だけでなく 5〜8 区間に分解計測（コールド 1 回＋ウォーム 3〜5 回）し、最大区間だけを標的にする。
2. **6 大高 ROI パターン**:
   - **P1**: 起動時の強制同期レイアウト排除（`focus()` / `selectionStart` / `offsetWidth` / `getBoundingClientRect()`）
   - **P2**: 非クリティカル CSS/JS の遅延分離＋ハッシュ付き `immutable` キャッシュ
   - **P3**: ランタイム初期化待機時間との並列事前展開＆スレッド先行起動、同期 OS シェル IPC のオフロード
   - **P4**: 遅いドライブ向け適応型 `(mtime, len)` インメモリキャッシュ＋サブディレクトリ mtime 監視
   - **P5**: 起動フラグの単体 A/B 実測
   - **P6**: 巨大非表示 HTML 遅延化前のトップレベル DOM 参照監査
3. **複数回統計検証**: コールド・ウォーム中央値・最小値を過去ベースラインと比較。
4. **ゼロデグレ検証ゲート**: 実ブラウザ E2E・単体テスト・静的契約の 100% 通過を必須化。

## ライセンス

MIT
