# ZMK Input Stream — Live Key Visualizer

![ZMK Version](https://img.shields.io/badge/ZMK-master-blue)

**キーの押下・離しとレイヤーの変化を、ブラウザの画面へリアルタイムに送る ZMK モジュールです。**

---

## ✨ 特徴

| 機能 | 内容 |
| --- | --- |
| ⚡ キーのストリーミング | 物理キーの押下・離しを、Studio の独自 RPC 経由で送信 |
| 🗂️ レイヤーの追跡 | 有効なレイヤーが変わったら、Web UI に通知 |
| 🖥️ Web ビジュアライザ | キー配列を描き、押したキーを光らせる。キーごとに違う音を鳴らし、一度でも押したキーに印を付ける |
| 📜 履歴 | FW の動作イベントとブラウザ側のキーイベントを、流れるログで表示 |

---

## 🚀 セットアップ

### 1. モジュールを追加する

`config/west.yml` に追加します。

```yaml
manifest:
  remotes:
    - name: zmkfirmware
      url-base: https://github.com/zmkfirmware
    - name: cormoran
      url-base: https://github.com/cormoran
  projects:
    - name: zmk
      remote: cormoran
      revision: main+custom-studio-protocol
      import: app/west.yml
    - name: zmk-feature-input-stream
      remote: cormoran
      revision: main
  self:
    path: config
```

### 2. キーボードの `.conf` で有効にする

```conf
CONFIG_ZMK_INPUT_STREAM_FEATURE=y
CONFIG_ZMK_INPUT_STREAM_FEATURE_STUDIO_RPC=y

# nanopb のエンコードに必要なスタック
CONFIG_ZMK_LOW_PRIORITY_THREAD_STACK_SIZE=2048
```

> 💡 `CONFIG_ZMK_STUDIO=y` も必要です（`studio-rpc-usb-uart` スニペットなど、転送方法の設定も併せて）。

### 3. Studio のロック解除を割り当てる

input stream は **保護されています**。配列の編集と同じく、Studio のロックを解除しないと開始できません。キーマップの好きなキーに `&studio_unlock` を割り当ててください。

### 4. Web UI を開く

1. キーボードを USB でつなぐ
2. Web UI を開き、**Connect Serial** を押す
3. Studio のロックを解除する
4. **Enable Stream** を押す

---

## 🖼️ Web UI の画面

```text
┌──────────────────────────────────────────┐
│ • Streaming  Layer 0   [Enable Stream]   │
├──────────────────────────────────────────┤
│ Keyboard Layout                          │
│  ┌───┬───┬───┬───┐                       │
│  │ A │ B │ C │ D │  （押すと青く光る）   │
│  └───┴───┴───┴───┘                       │
│       ● ＝ 一度でも押したキー            │
├──────────────────────────────────────────┤
│ Behavior Events   │ JS Key Events        │
│ #0  Key Press  A  │ A                    │
│ #0  Key Press  A  │ A                    │
└──────────────────────────────────────────┘
```

---

## 🧪 開発

```bash
# lint とテストをすべて実行
pre-commit run

# FW のユニットテストとビルドのテスト
python3 -m unittest

# Web のテスト
cd web && npm test
```

---

## ⚠️ 既知の問題

> [!WARNING]
> Web UI を切断してから配信を止めると、ZMK の `zmk_workqueue_lowprio_work_q` が送信の完了を待ったまま止まることがあります。ZMK 側のタイムアウト改善が必要です。

---

## 🔐 v2 の拡張（フォーク）

このフォークは、元の subsystem の識別子と v1 のフィールド番号をそのまま残しています。

### 変わらないこと

- `CONFIG_ZMK_INPUT_STREAM_SECURE=n`（既定）では、既存の Web UI と `enable_stream` / `disable_stream` は、引き続き Studio のロック解除を必要とします
- ZMK のキーマップ編集の権限は変わりません

### 新しくできること

新しいクライアントは次のことができます。

- プロトコルのバージョンと機能を確認する
- 物理キーとレイヤーの購読を別々に行う
- 押されているキー・有効なレイヤー・既定のレイヤー・レイヤーの優先順位を、一度に取得する（購読時に返り、隙間が空いたあとに再取得もできる）

通知には epoch と sequence number が付きます。キューがあふれたあとは全体の状態を送り直すため、離した通知が落ちても、キーが光ったままになりません。

### 通知と切断

- 通知は専用の低優先度ワーカーで送ります
- BLE のホストや USB を切断する、または出力先を変えると、購読と保留中の通知は消えます
- 分割したペリフェラルを切断しても、ホストへの配信は止まりません
- 送信中の転送処理は ZMK の転送層に依存します。USB/BLE の下位層の詰まりは、このモジュールだけでは回復できません

### 任意：認証と暗号化つきの表示チャネル（実験的）

> [!CAUTION]
> 安全性の検証はまだです。独立した第三者による監査は受けていません。新しい暗号プリミティブは実装していません。

- 方式：`Noise_IK_25519_ChaChaPoly_SHA256`
- 実装：[Noise-C](https://github.com/rweather/noise-c) の固定したサブセット

`config/west.yml`（リリースでは確認済みのコミットに固定してください）：

```yaml
manifest:
  remotes:
    - name: 4mplelab
      url-base: https://github.com/4mplelab
  projects:
    - name: zmk-feature-input-stream
      remote: 4mplelab
      revision: feature/secure-stream-v2
```

中央側（ホストにつながる側）の `.conf` に追加します。

```conf
CONFIG_ZMK_INPUT_STREAM_FEATURE=y
CONFIG_ZMK_INPUT_STREAM_FEATURE_STUDIO_RPC=y
CONFIG_ZMK_INPUT_STREAM_SECURE=y
CONFIG_ZMK_STUDIO_LOCKING=y
CONFIG_ZMK_INPUT_STREAM_MAX_CLIENTS=4
CONFIG_ZMK_STUDIO_RPC_CUSTOM_SUBSYSTEM_REQUEST_PAYLOAD_MAX_BYTES=256
CONFIG_ZMK_STUDIO_RPC_THREAD_STACK_SIZE=6000
```

- Studio のロック、Zephyr の設定の永続保存、暗号に使える乱数源が必要です
- `SETTINGS_NONE` は拒否されます
- 保護の有無はビルド時の設定です。変えたら書き直してください
- 無効のビルドには、保護のコードは入りません
- Bluetooth のペアリング・暗号化と、Studio の編集ロックはそのまま有効です

#### 対応クライアント（例：Chirakey）での登録

1. 信頼できるコンピュータでつなぎ、キーボードの Studio を物理的に解除する
2. **入力通知の登録**を選ぶ（解除中だけ、クライアントの公開鍵の登録と、キーボードの公開鍵の受け取りができます）
3. 秘密鍵はコンピュータの OS の資格情報ストアに保存されます。キーボード側は、秘密鍵と許可したクライアントの公開鍵を設定に保存します
4. 次回からは自動で認証し、新しいセッションの鍵を作ります。Studio がロック中でも、暗号化された表示のコマンドと通知は動きます。ただし、キーマップ編集のロックはこの認証では解除されません
5. 登録を消すには、Studio を物理的に解除してから、クライアントの登録の画面で操作します。キーマップや Bluetooth のペアリングはリセットされません

> [!IMPORTANT]
> 保護つきのビルドには、暗号化されていない入力通知の経路はありません。元の Web 例には、OS の資格情報ストアと v2 の Noise のアダプタがなく、保護なしの既定の設定向けです。保護を有効にしたら、古い例では入力を表示できません。古いクライアントは、Studio のほかの機能は使えます。

### セキュリティと性能の注意

**セキュリティ**

- 物理キーの位置やキーマップから、入力した内容が推測できる場合があります
- 保護なしのモードでは、Studio を解除すると通知を開始できます。再ロックしても、開始済みの配信は止まりません。アプリごとの認証ではありません
- 保護ありのモードは、登録した鍵の持ち主を認可するだけです。登録は信頼できるコンピュータで行ってください
- 実行ファイルの証明にはなりません。認可されたアプリ・その OS・抜き出された鍵が侵害された場合は防げません
- 暗号化はこの表示の経路だけを守ります。ほかの Studio の拡張や、キーボードの通常の HID／OS の保護は置き換えません

**性能**

- 認証と鍵交換は接続のときに一度だけ行います。通知ごとに、対称鍵の認証付き暗号と認証タグが必要です。CPU・通信量・メモリ・消費電力が増えます
- 暗号化は通知のワーカーで行い、キー入力の処理の外で動きます。ただし CPU と無線は共有するため、入力・表示の遅れやバッテリーへの影響がゼロとは保証できません
- この移植性のある Noise-C の実装は、ハードウェアの暗号支援を前提にしていません
- ファームウェアのビルド、Noise のテストベクタ、ネイティブのシミュレータのテストは確認済みです
- **未測定**：実機での、遅延・最大 RAM・バッテリーへの影響。コンパイル時の RAM の数字には、一時的な確保やスタックの最大使用量が含まれません

---

## 📚 関連ドキュメント

- [v2 のワイヤープロトコル](docs/protocol-v2.md)（クライアントを作るとき）
- Chirakey の表示の切り替えは、このフォークで独立したキーの購読を使います。保護なしのファームウェアで再ロックされていると、解除されるまでアプリ側でのフィルタリングに戻ります。Studio のロックの条件は元のままです
