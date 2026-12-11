---
description: AI ツール向けの共通コンテキスト。python-matplotlib-extension（editable な PDF・PNG・SVG・OLE の安全な保存・復元と、軸フォーマッティング・LaTeX ラベルを提供する matplotlib 拡張）の概要、憲章の適用、データのみを読む安全性の規約、AI ツールの担当、禁止事項を定める。
read_when: セッション開始時、editable ファイルの保存・読込や PowerPoint bridge を変更する前、およびプロジェクト固有のルールを確認・追記するとき。
---

# AI_CONTEXT.md

## Project Overview

matplotlib の拡張ライブラリ。data-only canonical package を埋め込んだ editable PDF・PNG・SVG・OLE の安全な保存・復元機能と、軸フォーマッティング・LaTeX ラベルユーティリティを提供する。

「editable」は、保存した画像ファイルまたはOLE objectを別のPython process / consoleで`Figure`へrestoreし、Matplotlib APIで追加編集できることを意味する。PowerPoint内の編集UIは提供しない。OLEはcanonical packageの受動的なデータ容器として扱う。

editable graphicsは通常形式と目視で区別できる`.mpl.png`・`.mpl.pdf`・`.mpl.svg`を使う。OLE/presentation連携のuser-facingな受け渡し形式は、Windows・Macとも通常に開ける`figure.mpl.png`へ統一する。OLEのnative file自体をこのPNGとし、raw `.bin`と`.mplpkg`は内部形式に限定する。Python側でPPTXを走査して対象objectを推測しない。汎用Packageの操作が不十分な場合は抽出専用verb/adapterを追加できるが、restore・編集・埋め込みコード実行は行わない。

Macでは別配布の抽出専用PowerPoint bridge（`macos-powerpoint-bridge/`）が、read-only AppleScriptで選択済みOLE Shapeを読み取り、既に保存済みのpresentation fileをread-onlyでコピーして使い、対応する内部OLE objectからnative editable PNGだけをローカル抽出する。PowerPointの汎用`save`コマンドはSave Asと同様にliveなdocument windowを対象fileへ付け替えてしまうため、live documentには一切呼ばない。ShapeとOOXML relationshipの対応は実PowerPointから採取したfixture（`tests/fixtures/powerpoint_mac/`）で検証し、複数objectから推測しない。slideはpresentation.xmlのslide ID listを辿って解決し、slideN.xmlのファイル名numberとAppleScriptのslide indexが一致するという前提を置かない（slide並べ替え後も正しく解決する）。bridgeはpresentationをdefaultでuploadせず、Figureをrestore・編集しない。

Windowsでは抽出専用PowerPoint bridge（`windows-powerpoint-bridge/`）が、稼働中のPowerPoint for Windowsへの読み取り専用COM automationで選択済みOLE Shapeを取得し、presentationの保存済みファイルからOOXML relationshipを解決して、対応する内部OLE objectからnative editable PNGだけをローカル抽出する。汎用のShape export（「図として保存」）はnative fileを保持しないことを実機で確認済みのため使用しない。bridgeはpresentationをdefaultでuploadせず、Figureをrestore・編集しない。

PPTX package生成とOLE bytesの埋め込みはportable OOXML処理としてMac・Linux・Windowsで可能にし、Windows COMやPowerPointを生成要件にしない。OS依存なのはactivationとselected-object exportである。restore/parser/presentation bridgeはdenylistでなくpositive exact allowlistを原則とし、Shape type、relationship/content type、normalized target、CFB stream、native filename、container/schema tag、class/dtype等が未知・追加・曖昧なら推測せず拒否する。

- **言語:** Python 3.11+
- **パッケージマネージャ:** uv（`uv sync` / `uv add`）
- **主要依存:** matplotlib, numpy, pypdf, olefile
- **ツール:** ruff（lint/format）, mypy（型チェック）, pytest
- **主要ディレクトリ:**
  - `matplotlib_extension/` — ライブラリ本体（pyplot.py, label_string.py, *.mplstyle）
  - `tests/` — pytest テスト（`tests/fixtures/powerpoint_mac/` は実PowerPoint for Macから採取したfixture）
  - `docs/dev-charter/` — 開発憲章（git subtree）
  - `macos-powerpoint-bridge/` — 別配布・macOS専用・抽出専用のPowerPoint bridge（独立したpyproject、本体への依存は一方向）
  - `legacy-migration-tool/` — 別配布・非推奨の legacy `.plt.pdf` 移行ツール（独立したpyproject）

## Applied Charter Principles

憲章参照: docs/dev-charter/CHARTER_INDEX.md でトピックを特定してから該当ファイルのみ読む

- **コミット形式:** Conventional Commits（feat/fix/chore/docs/refactor）
- **セキュリティ:** pre-commit（gitleaks, detect-private-key, detect-dotenv, check-local-charter-version, check-markdown-heading-language）CI で強制
- **コードの原則:** YAGNI・DRY（3回目で検討）・変更範囲最小限
- **コメント:** 「なぜそうするか」のみ。コードから自明な処理には書かない。
- **OSS 言語ポリシー:** 公開面（README・docstring・コミット）は英語、内部コメントは日本語 OK
- **dev-charter の変更:** `docs/dev-charter/` 配下のファイルを直接編集しない。変更が必要な場合は dev-charter リポジトリに Issue を立て、`git subtree pull` でアップデートを取り込む

### Charter Lookup

不明点が憲章に関係する場合は**全ファイルを検索せず**、以下の手順で参照する:

1. `docs/dev-charter/CHARTER_INDEX.md` を読み、該当トピックのファイルを特定する
2. 特定したファイル（原則 1〜2 件）のみを読む
3. 参照後にユーザーへ提案・確認を行う

推測で断定せず、憲章を参照してからユーザーに提案・質問する。

## Document Sync Rule

仕様・ルール・構成に変更が生じたとき、変更と同じ作業内で関連ドキュメントを更新する。
対象は docs/ 内のファイルに限らず、AI_CONTEXT.md・README.md 等のルートファイルも含む。

## Project-Specific Rules

- 依存管理は uv のみ（poetry は使わない）
- 型注釈は公開 API に必須
- live Python object serializer、`eval` / `exec`、file-selected import/class construction は editable file の保存・読込に使用しない
- untrusted inputのdiscriminatorはpositive exact allowlistで処理し、denylist fallbackやdynamic registry lookupを行わない。未知のserialized valueはload時に拒否し、未対応live objectはsave時にwarning付きskipまたはallowlist済みnumeric recoveryだけを行う
- NumPy array は `allow_pickle=False`、object/structured dtype 禁止
- 旧 object-bearing `.plt.pdf` の自動 restore は禁止
- 旧`.plt.pdf`は通常の`loadfig()`で常に拒否する。将来の変換機能は本体と別配布のdeprecated migration toolに限定し、最初のdeserialize直前にprocessごと1回の完全一致確認を要求する。非TTYはdefault拒否、自動化は`--allow-arbitrary-code-execution`のような明示flagを必須とする。確認やsubprocessを安全境界とはみなさず、隔離環境で`.mpl.png`へ一方向変換後、通常readerで再検証する
- format/security の正本は `docs/EDITABLE_FORMAT.md`（「Security Boundary」節に trust boundary を含む）。`SECURITY.md` は脆弱性の報告方法だけを書く定型文（dev-charter の標準）で、設計上の保証は書かない

## AI Tool Assignments

- **使用ツール**：Claude Code、GitHub Copilot
- **標準担当の正本**：`docs/dev-charter/AI_COLLABORATION_RULES.md` の「AI Tool Responsibilities」と「Rules for Multi-AI Usage」
- **プロジェクト固有の上書き**：なし

## Prohibited Actions

- シークレット・認証情報のコミット
- ハードコードされたローカルパスの使用
- `main` への直接 push（PR 経由のみ）
