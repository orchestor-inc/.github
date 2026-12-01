<div align="center">

<a href="https://www.orchestor.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/orchestor-inc/.github/main/profile/assets/wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/orchestor-inc/.github/main/profile/assets/wordmark-light.svg">
    <img alt="Orchestor" src="https://raw.githubusercontent.com/orchestor-inc/.github/main/profile/assets/wordmark-light.svg" width="300">
  </picture>
</a>

<br><br>

**AI で画像・動画・音声を生成。アプリからも、ターミナルからも、AI エージェントからも。**

テキストから動画、画像から動画、AI 画像生成、テキスト読み上げを、1 つのアカウントと 1 つのジョブ API で使えます。Seedance、Veo、Kling、MAGI-2、GPT Image 2、Nano Banana などのモデルに対応しています。Web アプリ、REST API、CLI、MCP、エージェントスキルのどこからでも同じ生成を実行できます。

<br>

[![Website](https://img.shields.io/badge/Website-orchestor.io-111111?style=for-the-badge)](https://www.orchestor.io)
[![Docs](https://img.shields.io/badge/Docs-orchestor.io%2Fdocs-111111?style=for-the-badge)](https://www.orchestor.io/docs/ja)
[![API](https://img.shields.io/badge/API-%2Fv1-111111?style=for-the-badge)](https://www.orchestor.io/docs/api-overview)
[![Changelog](https://img.shields.io/badge/Changelog-new_models-111111?style=for-the-badge)](https://www.orchestor.io/changelog)

[Web サイト](https://www.orchestor.io) · [ドキュメント](https://www.orchestor.io/docs/ja) · [API](https://www.orchestor.io/docs/api-overview) · [CLI](https://www.orchestor.io/docs/cli) · [MCP](https://www.orchestor.io/docs/mcp) · [料金](https://www.orchestor.io/pricing) · [変更履歴](https://www.orchestor.io/changelog) · [English](https://github.com/orchestor-inc/.github/blob/main/profile/README.md)

</div>

---

## Orchestor で作った AI 動画・画像の作例

<table>
<tr>
<td align="center" valign="top" width="33%"><a href="https://www.orchestor.io/media/changelog/magi-2.mp4"><img src="https://raw.githubusercontent.com/orchestor-inc/.github/main/profile/assets/magi-2.jpg" width="260" alt="Orchestor の MAGI-2 で生成した、腕に鳥がとまる人物の動画"></a><br><b>音声付きの動画</b><br><sub>MAGI-2・開始と終了のフレーム指定</sub></td>
<td align="center" valign="top" width="33%"><a href="https://www.orchestor.io/media/changelog/seedance-2-5.mp4"><img src="https://raw.githubusercontent.com/orchestor-inc/.github/main/profile/assets/seedance-2-5.jpg" width="260" alt="Orchestor の Seedance 2.5 で生成した、雲の上の山頂に立つ人物の動画"></a><br><b>文章や画像から動画</b><br><sub>Seedance 2.5</sub></td>
<td align="center" valign="top" width="33%"><a href="https://www.orchestor.io/media/changelog/nano-banana-2-1.mp4"><img src="https://raw.githubusercontent.com/orchestor-inc/.github/main/profile/assets/nano-banana-2-1.jpg" width="260" alt="Orchestor の Nano Banana 2.1 で生成した、紙細工の山と木の人形"></a><br><b>画像の生成と編集</b><br><sub>Nano Banana 2.1</sub></td>
</tr>
</table>

<p align="center"><sub>クリックすると動画を再生します。新しいモデルは<a href="https://www.orchestor.io/changelog">変更履歴</a>で案内しています。</sub></p>

## Orchestor の特長：AI 動画・画像・音声のモデルを 1 つの API で

- **多くのモデルを 1 つの API で。** 画像・動画・音声のモデルを、同じ認証、同じ非同期ジョブ、同じ結果 URL で扱えます。
- **どこからでも同じ生成を実行。** Web アプリで始め、REST API や `orc` で自動化し、MCP とスキルで AI エージェントに任せられます。
- **AI エージェント向けに設計。** ホスト型の MCP サーバー、インストールできるスキル、`llms.txt`、OpenAPI 仕様を公開しています。Claude Code、Codex、Cursor から追加の実装なしで生成できます。
- **クレジットで支払い。** 毎月のクレジットをモデルをまたいで使えます。詳しくは[料金](https://www.orchestor.io/pricing)をご覧ください。

## 使い方：Web アプリ、REST API、CLI、MCP サーバー、エージェントスキル

| | 向いている用途 | 始め方 |
| :--- | :--- | :--- |
| **Web アプリ** | ブラウザで画像・動画・ナレーションを作る。Canvas で制作の流れを組む | [orchestor.io](https://www.orchestor.io) |
| **REST API** | 自社の製品に生成を組み込む（`https://api.orchestor.io/v1`） | [API ドキュメント](https://www.orchestor.io/docs/api-overview) |
| **CLI** | ターミナル、スクリプト、CI から生成する | `curl -fsSL https://orchestor.io/install \| sh` |
| **MCP サーバー** | Claude Code、Codex、Cursor、ChatGPT などの MCP クライアント | `https://mcp.orchestor.io/mcp` |
| **エージェントスキル** | コーディングエージェントに生成と編集の手順を教える | `npx skills add orchestor-inc/skills` |

## クイックスタート：AI エージェント、API、CLI から動画と画像を生成

### AI エージェントに 1 つのプロンプトを渡す

Claude Code、Codex、Cursor に次の文を貼り付けます。

```text
`npx skills@latest add orchestor-inc/skills` で Orchestor のスキルを入れ、
https://mcp.orchestor.io/mcp の Orchestor MCP サーバーに接続してサインインしてください。
そのあと白い背景に赤い立方体の画像を生成し、ジョブが終わったら URL を教えてください。
```

Claude Code では MCP サーバーを直接追加することもできます。

```bash
claude mcp add --transport http orchestor https://mcp.orchestor.io/mcp
```

### API を呼び出す

```bash
curl --request POST https://api.orchestor.io/v1/image-router/generate \
  --header "Authorization: Bearer $ORCHESTOR_API_KEY" \
  --header "Content-Type: application/json" \
  --header "Idempotency-Key: $(uuidgen)" \
  --data '{"model":"gpt-image-2","prompt":"白い背景に置かれた赤い立方体","mode":"async"}'
```

応答に含まれる `status_url` と `result_url` で、ジョブの状態と結果を取得します。[API クイックスタート →](https://www.orchestor.io/docs/quickstart)

### CLI を使う

```bash
curl -fsSL https://orchestor.io/install | sh
orc auth login
orc creative image generate --model gpt-image-2 --prompt "白い背景に置かれた赤い立方体" --wait
```

## オープンソース：AI 動画生成の CLI、エージェントスキル、Claude Code プラグイン

| リポジトリ | 内容 |
| :--- | :--- |
| [**cli**](https://github.com/orchestor-inc/cli) | Orchestor CLI `orc` のリリース、インストールスクリプト、Issue |
| [**skills**](https://github.com/orchestor-inc/skills) | 画像・動画・音声を生成するエージェントスキル。`npx skills` で入れられます |
| [**orchestor-plugin**](https://github.com/orchestor-inc/orchestor-plugin) | スキルと MCP 接続を 1 つにまとめた、Claude Code などのコーディングエージェント向けプラグイン |

## リソース

- **ドキュメント:** [orchestor.io/docs](https://www.orchestor.io/docs/ja) · [English](https://www.orchestor.io/docs/en)
- **API リファレンス:** [API の概要](https://www.orchestor.io/docs/api-overview) · [OpenAPI 仕様](https://www.orchestor.io/openapi/spec3.json)
- **AI エージェント向け:** [llms.txt](https://www.orchestor.io/llms.txt) · [MCP の設定](https://www.orchestor.io/docs/en/agent-setup)
- **変更履歴:** [orchestor.io/changelog](https://www.orchestor.io/changelog)
- **サポート:** [CLI の不具合を報告](https://github.com/orchestor-inc/cli/issues) · [お問い合わせ](https://www.orchestor.io/contact) · [セキュリティ](https://github.com/orchestor-inc/cli/blob/main/SECURITY.md)

---

<div align="center">
<sub><a href="https://www.orchestor.io">Orchestor</a> — AI で画像・動画・音声を生成。<a href="https://github.com/orchestor-inc/.github/blob/main/profile/README.md">Read in English</a></sub>
</div>
