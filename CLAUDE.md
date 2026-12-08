# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

回答・ドキュメントは日本語で書くこと。

## 概要

AI駆動開発向けテスト戦略の標準。成果物は Markdown で、アプリでもライブラリでもない。概要・読む順番は [README.md](./README.md)、検査とコントリビュートの流れは [CONTRIBUTING.md](./CONTRIBUTING.md)。

リポジトリは次の 4 つに分かれる。

| パス | 位置づけ | 配布 |
|---|---|---|
| `docs/testing/` | 標準の本体（方針書 `01`〜`05`、`trs/_template.md`、`templates/`）。**言語中立で自己完結**する。プログラミング言語のコード例を置かず、`docs/testing/` の外へリンクせず、このリポジトリ固有の語（`src/`、サンプル TRS の ID など）を書かない。`lint:portable` が検査する | する |
| `skills/` | 導入先のテスト実装の品質を 100 点満点で採点するエージェント向けスキル(`test-quality-score/SKILL.md`)。`docs/testing/` と同じく言語中立で自己完結し、`lint:portable` が検査する。標準の規則は書き写さず節番号で参照する | する |
| `examples/kotlin-spring/` | 標準を Kotlin + Spring Boot に導入した一例。自己完結の Gradle プロジェクトで、Gradle のコマンドはすべてこのディレクトリで実行する。標準の各文書に対応する実現例・コード例は `docs/<文書番号>.md`（`01`・`02-1`・`02-2`・`02-3`・`03`・`04`）にあり、`src/` と同期させる。サンプルの TRS は `docs/trs/` にある。`todo` はサンプルの要件（TODO-001）に対応するサンプル領域で、製品コードではない | しない |
| `docs/records/` | このリポジトリ自身の運用・パイロットの記録 | しない |

`01-test-policy` → `02-1-types-and-pbt` → `02-2-execution-and-mutation` → `02-3-e2e` → `03-trs-guideline` → `03-1-traceability-checks` → `03-2-generation-flow` → `04-regression-governance` → `05-adoption-guide` と `trs/_template.md` は相互にリンクしているので、見出しやファイル名を変えるときはリンク切れに注意する。

## 品質ゲート（変更内容ごとに通すもの）

| 変更 | 実行するもの | CI |
|---|---|---|
| `*.md` | `npm ci && npm run lint`（`lint:md` = markdownlint-cli2、`lint:refs` = 02-1〜02-3 と 03・03-1・03-2 の節番号参照とリンク〔振り直し前の接頭辞を旧形式として失敗にする。`docs/records/` は履歴なので旧接頭辞を許し、節番号を照合しない（リンクの実在は検査する）。自己テスト付き〕、`lint:portable` = `docs/testing/` と `skills/` の言語中立・自己完結〔外へのリンク、言語のコードブロック、このリポジトリ固有の語、`skills/` の Markdown 以外のファイル。自己テスト付き〕、`lint:id-changes` = 既存の ID の変化を列挙するスクリプトの自己テスト、`lint:mermaid` = 全 mermaid ブロックを実レンダリングし、構文エラーと、描画した幅が 900px を超える図を失敗にする〔高さは検査しない〕。Chrome を起動するので遅い）。`lint:md:fix` で自動修正 | `lint.yml` |
| `examples/kotlin-spring/` の `src/`・`build.gradle.kts`・`docs/*.md` のコード例・`docs/trs/`・`docs/trs/generated/`・`docs/basic-design/`、`docs/testing/trs/_template.md`、`docs/testing/templates/requirements.md` | `cd examples/kotlin-spring` してから `./gradlew detekt ktlintCheck test integrationTest`(`integrationTest` は Docker が必要)、続けて `./gradlew pitest` と `./gradlew pitest -Ppitest.domainOnly=true`(層1の全対象と、ドメイン層だけの2回。閾値はどちらも 80%、夜間の実行は 70%)。`src/e2eTest` や `src/main/resources/static/` を変えたときは `./gradlew e2eTest` も(Docker とブラウザ〔Chromium〕が必要。`examples/kotlin-spring/README.md` の「E2E のセットアップ」) | `kotlin-samples.yml`(`test` / `integration` / `e2e` ジョブ)/ `nightly-mutation.yml` |
| 生成物(`examples/kotlin-spring/docs/trs/generated/`)を変える PR | 既存の ID(US・UC・AC・`C-xx`)が消えた・変わった、既存の AC が `@pending` になった、過去に使った ID が戻った、ID に結び付かない Gherkin が変わった、生成物のファイルが無くなったときは、PR 本文の `## 既存の ID の変化` に ID ごとの理由を書く(`- <ID>: <理由>`)。`scripts/check-id-changes.mjs` が列挙し、理由がなければ失敗にする。履歴を読むので `fetch-depth: 0` が要る | `pr-id-changes-check.yml` |
| バグ修正 PR | タイトルを `fix:` で始め、`gh pr create --template bug_fix.md` で作る(還元先・完了条件の欄が出る)。`scripts/check-bug-fix-pr.sh` が欄の有無と未チェックの完了条件を検査する | `pr-bug-fix-check.yml` |

- `gradle` ではなく必ず `./gradlew` を使う。`docs/testing/` の `02-1`・`02-2` にはコード例を置かない。コード例は `examples/kotlin-spring/docs/*.md`（`02-1.md`・`02-2.md` など）にあり、`examples/kotlin-spring/src/` と同期させる。どちらかを変えたら、もう一方も同時に更新して通す。
- `examples/kotlin-spring/docs/trs/`（サンプルの TRS）、`examples/kotlin-spring/docs/trs/generated/`（サンプルの TRS の生成物）、`examples/kotlin-spring/docs/requirements/`（サンプルの要件定義書）、`examples/kotlin-spring/docs/basic-design/`（サンプルの基本設計書）、`docs/testing/trs/_template.md`、`docs/testing/templates/requirements.md` は `./gradlew test` の入力でもある。`./gradlew test` は層1のみ(Spring・Docker 不要)で、Spring・Testcontainers を使うテストは `src/integrationTest` と、実ブラウザで操作する `src/e2eTest` にだけ置き、ブラウザ操作(Playwright)は `src/e2eTest` のみ(`ExecutionBoundaryTest` が検査)。層1で実行されないテスト(JUnit の `@Test` 等。層1は Kotest のランナーだけ)は `UnrunTestDetectionTest` が検査する。`TraceabilityTest` が、TRS ファイルと同名の生成物のファイルを組にして読み、(`src/test`・`src/integrationTest`・`src/e2eTest` を照合し)、pending でない全 AC にテストが紐づくことと、AC 番号が TRS 間で一意であることを検査する。`TraceabilityMatrixTest` が、TRS ファイルの §7 とテストから作った表との一致を検査する。TRS を編集したら Gradle も通す。
- コードブロックには必ず言語を指定する(MD040)。本文中の生 HTML は禁止(MD033)。表の罫線整列(MD060)と行長(MD013)は無効化済み。
- `docs/testing/` か `skills/` を変えたら `lint:portable` も通る必要がある。`skills/` には Markdown だけを置く。許可するコードブロックの言語は `gherkin` / `mermaid` / `markdown` / `text` だけで、禁止する語の一覧は `scripts/check-portable.mjs` にある。ツール名は括弧の例示（例: PIT、Stryker）に留める。

## 書き方の規約

- 図は ASCII ではなく **Mermaid** を使う。図は本文の幅(約 900px)に収める。`LR` で横に一列に並べて長くなるときは、`TB` にする・段に分けるなど向きや配置を変え、1 つのノードに文字を詰め込まない。幅が 900px を超える図があると `lint:mermaid` が失敗し、CI の `lint` ジョブが落ちる(高さには機械的な閾値がなく、縦に極端に長くならないよう自分で判断する)。GitHub 上ではノードの 1 行に全角約 7 字(半角は約 0.5 字)しか入らず、8 字目で語の途中で折れるので、7 字以内で語の切れ目に `<br/>` を入れる(8 字の語を含む図は `classDef default font-size:14px` にすると収まる)。図を追加・変更したら `npm run measure:mermaid -- <変更した md>` で幅・高さ・縦横比を測って確かめられる(引数を省略するとリポジトリの全 Markdown が対象で、`--png` を付けると画像も確認できる。閾値と測り方は `lint:mermaid` と同じ)。手元の描画は GitHub の表示と一致しないため、mermaid の図と Markdown の表を追加・変更した PR は、マージ前に GitHub 上の表示も確かめる(手順は「サブエージェントチーム」の 6)。
- 文章は次の 4 原則と 2 つの数値の目安で簡潔にする。機械では検査せず、`spec-reviewer` がレビューで確かめる。
  1. 同じ規則は 1 か所にだけ書き、ほかの文書からは参照する。
  2. 規則・理由・書式の細目を分ける。理由は規則と別の文にし、書式の細目は表か別の小見出しに移す。
  3. 3 つ以上の要素の関係は図に、並んだ規則は表にする。表のセルには要点だけを書く。
  4. 括弧の中に括弧を書かない。補足が長いときは別の文にする。
  - 目安1: 一文が 80 字を超えたら分ける。表・見出しは数えない。
  - 目安2: 小見出しの下の地の文が約 1,000 字を超えたら、さらに小見出しに分けるか、図・表にできないかを見直す。分けた結果として節が長いのは許容する。
- サンプルコードは `examples/kotlin-spring/` に置き、**Kotlin + Spring Boot 4.1.x**(TypeScript 等は使わない)。Spring Boot 4 ではテストスライスのパッケージ名等が 3.x と異なるため、確認できていない API はコードに書かず、公式リファレンスで確認するよう注記する。
- `docs/testing/` と `skills/` には、プログラミング言語のコード例、それぞれの外へのリンク、このリポジトリ固有の記述（サンプルのパス・ID・検査クラス名・PR/Issue 番号）を書かない。実現例・コード例・実測は `examples/kotlin-spring/docs/`、運用の記録は `docs/records/` に書く。
- 型ガードレール(規範は `docs/testing/02-1-types-and-pbt.md` §2、Kotlin の実装は `examples/kotlin-spring/docs/02-1.md`): ドメインの値はプリミティブ(`String` / `Int` 等)で持たず、コンストラクタで検証する Value Object にする。状態は `sealed` 型で表し、`when` に `else` を書かない。`allWarningsAsErrors` により非網羅の `when` はビルドエラーになる。
- PBT が失敗したら `02-1` §3.3.1 の手順（Kotlin の例は `examples/kotlin-spring/docs/02-1.md`）に従い、縮小後の反例を Example テストとして固定する。シード付き(`PropTestConfig(seed = …)`)のテストは再現確認だけに使い、コミットしない。
- 期待値の正は `03` §3.1 に従う。承認済みの仕様書(要件定義書・基本設計書・TRS の人が合意する節)、承認済みのデザインの順で、定めがなければ Open Issue として人間が決める。TRS の AC と期待結果は仕様書から生成した展開で、手で直さず、入力を直して再生成する。生成の誤りは、そのまま再生成する(`03-2` §4)。既存コードの挙動から期待値を逆生成しない(`03` §3.2)。
- TRS の Open Issues は解決後も行を削除しない。AC / UC 番号は TRS 間で一意にする。

## バックログ(Issue)の運用

- 優先度は `priority:high` / `medium` / `low` のラベルで表す。定義は各ラベルの説明を正とする。
- オーナーの判断が要る Issue には `needs-decision` ラベルを付け、判断が済んだら外す。付けるのは、選択肢のある判断(方式・位置・範囲の選択、仕様や期待値が未定のもの、方針書やゲートの設計変更)に限る。CODEOWNERS 対象のため PR の承認が要るだけで選択肢がないものには付けない。
- 何を決めるのかは、Issue 本文の「注意」欄に書く。
- grill-me でオーナーが選択肢を選んだ(合意した)Issue は、AI が決定内容をコメントに残し、確認を取らずに `needs-decision` を外す。外すのは対象 Issue 本人の判断が済んだときだけで、オーナーが未決のまま終えた論点は外さない。規模が大きければ、同じタイミングで 1 Issue 1 PR の単位に分割する。
- Issue の棚卸し(全件の優先度付けと `needs-decision` の抽出)は、セッション開始時と大きな PR のマージ後に行う。AI は頼まれるのを待たず、実施を提案する。棚卸しは読み取り専用で、ラベルの付け替えやクローズは指示があったときだけ行う。例外は次の週次運用レポートのクローズである。
- 週次運用レポート(`ops:weekly`)は、次の週のレポートが起票されていたら、棚卸しのときに AI が確認を取らずに閉じる。夜間の失敗など、人の判断が要る値があるものは閉じずに報告する。月次の欄が未確認のレポートも閉じない。

## 変更してはいけないもの(人間の承認が必要)

`01`・`04` に定めたとおり、AI は方針書・規程・期待値を単独で変更しない。変更は PR で人間の承認を得る(`.github/CODEOWNERS` 対象)。
特に、ゲートを通すために次を弱めない。

- `examples/kotlin-spring/src/test/kotlin/com/example/architecture/`(Konsist による検査・テスト保護)
- `examples/kotlin-spring/build.gradle.kts` の pitest 閾値・`excludedClasses`、`examples/kotlin-spring/config/detekt/detekt.yml`、`.markdownlint-cli2.jsonc`、`scripts/`(`lint:portable` の禁止語・許可リスト、`lint:mermaid` の幅の閾値など)と `package.json` の `lint` からの `lint:portable` の除外、`examples/kotlin-spring/docs/`・`docs/records/`、`.github/`
- テストの無効化(`@Disabled`、`xdescribe` 等)。意図的な無効化の手順は `04` §3.4.1

## サブエージェントチーム(リーダー向けの運用)

変更種別ごとの役割は `.claude/agents/` に定義してある(`doc-author` / `kotlin-sample-engineer` / `spec-reviewer` / `gate-guard`)。Issue / PR の運用は `issue-triage` / `issue-autopilot` / `grill-me` のスキルで足りるため、エージェント化していない。`.claude/agents/` には README を置かない(エージェント定義として読み込まれる恐れがあるため)。運用はこの節に書く。

| 役割 | 担当 | 権限 |
|---|---|---|
| `doc-author` | 方針書(01〜05)・`skills/`・README・CONTRIBUTING・TRS・`docs/records/`・`examples/kotlin-spring/docs/*.md` の地の文の執筆。`docs/testing/` と `skills/` の言語中立を保つ | 書き込み可 |
| `kotlin-sample-engineer` | `examples/kotlin-spring/` の `src/` と `examples/kotlin-spring/docs/*.md` のコード例の同期 | 書き込み可 |
| `spec-reviewer` | AC/UC 番号の一意性、期待値の出所、相互リンク、`examples/kotlin-spring/docs/*.md` と `examples/kotlin-spring/src/` の同期、`docs/testing/` と `skills/` の言語中立・自己完結、図を描画したときの見え方、文章の簡潔さ、非公開情報の混入 | 読み取り専用 |
| `gate-guard` | 保護対象に触れていないか、ゲートを弱める変更がないか。結果は「ゲート弱体化: なし / あり」と「承認: 要 / 不要(理由)」の2軸 | 読み取り専用 |

1. 作成側(`doc-author` / `kotlin-sample-engineer`)は、リーダーが worktree で起動する。Issue 本文、ブランチ名、実施範囲(PR 作成まで / マージまで)をプロンプトで渡す。作成側はコミットしない。
2. 作成側が品質ゲートを通した後、`spec-reviewer` と `gate-guard` を並列に起動する。指摘があれば作成側に戻して直し、再度ゲートとレビューを通す。
   - レビュー役の終了後、リーダーはレビュー対象の worktree で `git status -s` と `git log` を起動前と比べる。差分があれば原因を調べ、拒否リスト(`.claude/hooks/readonly-bash.sh`)に足す。見えるのは git の状態だけで、GitHub 側の書き込みと worktree の外は検知できない。
   - 追加のレビューは、再レビューで重大度「高」が残るか新たに出たときだけ、修正して行う。中・低はリーダーが直接確認する。同じ「高」が2回続いたら、設計方針の誤りを疑ってアドバイザーに相談する。解消しなければ PR 本文で人間に委ねる。
3. 保護対象(下記「変更してはいけないもの」)に触れる作業の後は、`gate-guard` を必ず起動する。`tools` は書き込めるパスの制限ではない。読み取り専用のレビュー役(`spec-reviewer` / `gate-guard`)にだけ、frontmatter の PreToolUse フック(`.claude/hooks/readonly-bash.sh`、書き込み系 Bash の拒否リスト)を足す。書き込み可の役割にはフックを足さない。フックが動く前提は、信頼済みのフォルダであること、対話セッションであること(`-p` では登録されない)、Claude Code v2.1.295 以上であることである。検出は `gate-guard` の独立レビューと、PR の段階の CODEOWNERS 承認でも行う。
4. `gate-guard` が「ゲート弱体化: あり」を返したら、リーダーは作成側に戻して直させる。「承認: 要」を返したら、リーダーは PR 本文に該当ファイルと理由を書き、単独でマージしない。
5. 定義の反映は即時とは限らない。`subagent_type` が解決しないときはセッションを再起動する。
6. mermaid の図か Markdown の表を追加・変更した PR は、マージ前に、リーダー(主セッション)が PR のブランチのファイル表示(`https://github.com/<owner>/<repo>/blob/<branch>/<path>`)を Chrome で開き、変更した図・表をスクリーンショットで確かめて、所見を PR 本文に書く(必須。それ以外の PR は不要)。理由は、GitHub の Mermaid は手元の `mmdc` より字幅が広く折り返し位置が変わること、図の右下に拡大縮小ボタンが重なること、表も GitHub 上で列幅・折り返しが崩れうることである。手元の `measure:mermaid` の結果は GitHub の表示と一致しないので代わりにならない。作成側(`doc-author` / `kotlin-sample-engineer`)は手元の描画で確かめ、報告に変更した図・表の一覧を書く。レビュー役(`spec-reviewer`)はブラウザを使わず、折り返しの最終確認をこの確認に委ねる。Chrome が使えないときは、その旨を PR 本文に書き、オーナーに確認を委ねる。

## Kizuna (Long-term Memory)

Memories are captured and recalled automatically via hooks. For active queries:

| Command | Description |
|---------|-------------|
| `kizuna search <query>` | Search this project's memories |
| `kizuna search <query> --cwd <path>` | Search another project's memories |
| `kizuna list --session <id>` | List chunks from a specific session |
| `kizuna stats` | Show database statistics |
