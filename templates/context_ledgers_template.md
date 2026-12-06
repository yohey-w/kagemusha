# Context Ledgers — three ledgers per case ／ 案件がもつ3つの台帳

**EN.** Work is the operation of sharpening context until it is dense enough to act on with confidence. Break a case into three ledgers — **facts**, **holes**, **forks** — and the question "where is a human actually needed?" answers itself: only at the forks a human must decide.

**JA.** 仕事とは、コンテキストを「確実に動ける濃さ」まで詳細化する操作の連なり。案件を**事実／穴／分岐**の3台帳に割ると、「人の判断がどこで要るか」が住所つきで見える。**人の出番は、分岐のうち人が決めるものだけ。**

This is an extension of `ssot/` (**the current state, overwritable**). History stays in `judgment/decisions_journal.md` (**append-only**). The split is unchanged.
これは `ssot/`（いまの状態・上書き可）の拡張。履歴は `judgment/decisions_journal.md`（追記のみ）に残す——分離は保つ。

## Start here ／ 始め方

```sh
mkdir -p projects/<name>/ledgers
cp templates/ledger.yaml.example projects/<name>/ledgers/ledger.yaml
```

`ledger.yaml` is the single source of truth. Any `facts.md` / `holes.md` / `forks.md` are **generated views** — if you write them by hand, say so at the top of the file.
正本は `ledger.yaml` 1本。`facts.md` / `holes.md` / `forks.md` は**生成ビュー**——手書きするなら冒頭に「YAMLが正本・このMDは生成物」と明記する。

Case data lives under `projects/`, which the allowlist `.gitignore` makes structurally uncommittable. Only this template and the `.example` ship.
案件データは `projects/` 配下＝allowlist .gitignore で構造的にコミット不能。出荷するのはこのテンプレと `.example` だけ。

---

## 1. The three ledgers ／ 3台帳の定義

| Ledger | One row is | Rule |
|---|---|---|
| **facts** 事実 | one confirmed fact, with its source | **no guesses.** If you have not seen the primary source, it is a hole, not a fact |
| **holes** 穴 | one unknown, plus **who can fill it** | a hole without a filler is a wish, not a hole |
| **forks** 分岐 | one decision, plus **who decides** | a fork without options and consequences cannot be decided |

## 2. Columns ／ 各列の意味

**facts**

| field | meaning |
|---|---|
| `id` | `F-001` — prefix by kind so cross-references are unambiguous |
| `title` | the fact, in one line |
| `status` | `confirmed` |
| `kind` | counterpart's current state ／ agreed ／ our own implementation state（相手の現状／合意済み／こちらの実装状態） |
| `source` | `file:line` ／ `mail:YYYY-MM-DD` ／ `talk:<transcript name>@HH:MM:SS` ／ `talk:HH:MM:SS` (resolves automatically only when exactly one transcript name contains the `fresh` date ／ `fresh` の日付を名前に含む逐語がちょうど1本のときだけ機械で解決できる) — where you saw it. **An address to open, not a citation to trust**（下の「`title` は目次」） |
| `fresh` | the date the fact was true |

**EN.** **`title` is the table of contents; `source` is the page.** A one-line title drops the hedge ("maybe"), the question that drew the answer out, and which seat the speaker was answering from. Before you state what the counterpart said — or that they never said it — and before you draft a question to them, open `source` and read around it. "Not in the ledger" is a sentence about the ledger, not about the meeting.

**JA.** **`title` は目次、`source` は本文の頁。** 1行の title からは、留保（「かもしれない」）・その答えを引き出した問い・相手がどの立場で答えたかが落ちる。相手の発言に触れて答えるとき、「言っていない」と言うとき、相手への問いを作るときは、`source` を開いて前後を読む。「台帳に無い」は台帳についての文であって、会議についての文ではない。

**EN.** A `talk:` source points into a verbatim transcript. **Keep the transcript exactly as the recognizer wrote it, homophone errors included, and never make a corrected copy** — the copy becomes a second source of truth, and its lines stop matching the timestamps. Write the misreadings you notice into a side table next to the ledger (`projects/<name>/ledgers/mishearings.md`: as written → read as) and hand that table to whoever reads the transcript next. A bare `talk:HH:MM:SS` does not say *which* meeting; once a case has more than one transcript, write `talk:<transcript file name without extension>@HH:MM:SS`.

**JA.** `talk:` の出典は逐語（文字起こし）を指す。**逐語は、音声認識が書いたとおりに、同じ音の別の字の誤りごと残す。直した版は作らない**——直した版は2つ目の正本になり、行と時刻が合わなくなる。気づいた聞き違いは、台帳の隣の対応表（`projects/<name>/ledgers/mishearings.md`：書かれた字 → 読む字）に足し、次に逐語を読む者へその表を渡す。無印の `talk:HH:MM:SS` は「どの会議か」を言っていない。逐語が2本以上になったら `talk:<逐語ファイルの名前（拡張子なし）>@HH:MM:SS` と書く。

字面の検索は、書かれたとおりの言葉しか拾わない（言い換えと聞き違いを落とす）。`source` を機械でたどって前後を読ませる道具が [`skills/meaning-search/`](skills/meaning-search/SKILL.md) にある（**beta**）。
A literal search only finds a record written the way you searched for it. [`skills/meaning-search/`](skills/meaning-search/SKILL.md) (**beta**) follows `source` mechanically and reads around it.

**holes**

| field | meaning |
|---|---|
| `why` | which deliverable or fork stalls without it（これが無いと何が止まるか） |
| `fills_by` | **4 values**: `counterpart` 相手／`material` 資料／`research` 調査／`owner` 本人 |
| `material` | which document, when `fills_by: material` |
| `how` | ask at the next meeting ／ send an email ／ have the team look it up |
| `due` / `priority` | `must_<meeting>` ／ `nice_<meeting>` ／ `later` |
| `blocks` | IDs of the facts/forks that stall |
| `status` | `open` ／ `filled` ／ `dropped` |

**EN.** When research comes back "not found," always record two things together: the **scope actually covered** (where you looked, how far) and the **next move to widen that scope**. A hole stays `open` as long as a next move exists — that is what keeps it detectable as workable, instead of silently read as "checked, nothing there."

**JA.** 調査の結果が「見つからない」のときは、**射程(どこをどう見たか)**と、**射程を広げる次の一手**を必ず併記する。次の一手が存在する限り穴は `open` のまま(＝着工可能として検知され続ける)。

**EN.** The next move must always be searched in this order: **① other methods/parameters of the same tool (inventory the tool's own menu) ② a different tool ③ build it yourself.** Never skip ① and jump to ③. Do not compress "this method can't do it" into "this goal can't be done with tools" — record the constraint at the method level, not the goal level. Example (anonymized): reading a spreadsheet as plain text collapsed the tab names — the same connection had an xlsx download available all along, unused because nobody checked the tool's own method list first.

**JA.** 次の一手は必ずこの順で探す——**①同じツールの別メソッド・別パラメータ(ツール一覧の棚卸し) ②別のツール ③自作**。①を飛ばして③へ行かない。「このメソッドはできない」を「この目的はツールでできない」へ圧縮しない(制約はメソッド単位で記録する)。実例(匿名化): 平文読取でスプレッドシートのタブ名が潰れた——同じ接続にxlsxダウンロードが最初から存在していたが、ツール自身のメソッド一覧を先に棚卸ししなかったため未使用のままだった。

**EN.** The same rule applies when the "not found" is about **the system you are describing** — "the current screen cannot do X," "that option does not exist." Before saying it or writing it, open the actual screen and walk **every choice it offers**, and read your own earlier test records for that screen. Observed twice on the same day, same shape (the second came to light three days later; anonymized): asked mid-meeting, an agent told its owner that a setup screen offered only one way to make a choice, and the owner passed that on to the customer as the answer. It had answered from a partial read of the code without opening the screen; the same screen had another way, which the agent itself had walked through in a rehearsal six days earlier. That evening it wrote into the spec, as a must-build feature, a screen for a case that the existing behavior already handled — that day's own hand-test record said so. A sub-agent caught it three days later, when it stopped before building the feature. Both times the answer was already in the screen or in the agent's own record, and both times the claim had reached the customer or the spec.

**JA.** 「見つからない」が**自分の説明している仕組みについての否定**——「今の画面では X はできない」「その選び方は無い」——のときも同じ。口で答える前にも、書く前にも、実物の画面を開いて**選べる道を全部**たどり、その画面について自分が過去に通した試験の記録を読む。同じ日に、同じ型で2回あった(2件目が分かったのは3日後・匿名化): エージェントが会議中に「この設定画面で選べる道は1つだけ」と伝え、そのまま客への回答になった。画面を開かず、コードの一部の読みで答えていた——同じ画面に別の道があり、エージェント自身が6日前のリハーサルでその道を通していた。その日の夜には、いまの動きでもう扱えている場合のための画面を「必須の機能」として仕様に立てた——その日の手作業の検証記録に、そう出ていたのに。3日後、実装を受けたサブエージェントが手を止めて気づいた。2回とも答えは画面か自分の記録にあり、2回とも主張は客への回答か仕様にまで届いていた。

**EN.** When the search term is an **abbreviation or nickname** and it comes back empty, search again from the **full name** before recording "unknown." Example (anonymized): a vendor was referred to only by a three-letter abbreviation; the agent grepped the project folder for those three letters and reported "unconfirmed" three times. The vendor's full legal name — with the abbreviation spelled out — was in the project's own saved chat log; one search on a fragment of the full name found it.

**JA.** 検索語が**略称・呼び名**で0件のときは、「未確認」と書く前に**元の名前の側から**引き直す。実例(匿名化): 取引先がアルファベット3文字の略称でだけ呼ばれていた。エージェントはその3文字で案件フォルダを grep し、「未確認」と3回報告した。正式名称(略称の元の綴りつき)は、案件の手元に保存したチャットの記録にあった——正式名の一部で1回引けば出た。

**EN.** A negative or a share — "none of the other runs has this," "only 3–4% is copied" — is only as wide as the measurement behind it. Before saying it, check two things: the listing was not cut off by a row limit, and the measure covers what the claim covers. Observed twice in one week (anonymized): an agent counted which past runs showed a failure pattern from a listing capped at 40 rows; the later runs were past the cap, and on a second look two recent runs started from scratch both carried the pattern's cause. Later, it told its owner that a set of generated documents was "only 3–4% copied," a figure taken from exact line matches between documents. The owner asked it to check whether the documents really did not overlap; re-measured for restatements and for copies inside a single document, the overlap was far larger, and the first answer was withdrawn.

**JA.** 否定や割合——「ほかの回には無い」「写しは3〜4%だけ」——は、その裏の測りの幅までしか言えない。言う前に2つ見る: 一覧が件数の上限で切れていないか、測りが主張の範囲を覆っているか。1週間に2回あった(匿名化): エージェントが、失敗の型が過去のどの回に出たかを、40件で切れた一覧から数えた。後のほうの回は上限の外にあり、見直すと、最近の、最初からの通し2回とも、その型の原因を持っていた。そのあと、生成した文書について、持ち主に「写しは3〜4%」と答えた。文書の間の行の完全一致だけで出した数字だった。持ち主が、本当に重なっていないか確かめるよう求めた。言い直しと1本の中の写しまで測り直すと、重なりはずっと大きく、最初の答えは取り下げた。

**forks**

| field | meaning |
|---|---|
| `options` | 2–3, each with a `consequence` in money / deadline / relationship / implementation terms |
| `decides_by` | **4 values**（下の§3） |
| `recommend` + `why` | your pick and one line of reasoning — never leave the human to choose blind |
| `depends_on` | hole IDs that must be filled first |
| `status` | `open` ／ `decided`（+ `decision`） |

## 3. `decides_by` — who decides ／ 誰が決めるか

| value | when | 意味 |
|---|---|---|
| `owner` | value, promises, irreversible, taste | **人（依頼主）が決める**。ここだけが人の出番 |
| `counterpart` | the other party's domain, timing, their own operation | 相手が決める |
| `contract_change` | the answer changes a signed agreement | 契約変更が要る |
| `agent` | everything else — **set a default, act, report afterwards** | エージェントが決めて事後報告 |

**The discipline is the fourth value.** Without `agent`, every open question drifts to `owner` and the human becomes the bottleneck again. The test: *value, promise, irreversibility, taste* — if none apply, it is not the human's fork.
**規律の本体は4つ目の値。** これが無いと未決が全部 `owner` に流れ、人がまたボトルネックになる。判定は「価値・約束・不可逆・好み」——どれでもなければ人の分岐ではない。

## 4. Operating loop ／ 運用

| phase | what happens to the ledgers |
|---|---|
| **before** 準備 | refresh holes and forks, then **deliver** them — to the human (only `decides_by: owner`, one topic at a time) and to the assistant (the whole file) |
| **during** 会議 | the meeting is **the place where the counterpart fills holes and decides their forks**. Nothing else belongs on the agenda |
| **after** 会議後 | update: facts gained, holes closed, new holes opened, forks resolved |
| **audit** 監査 | re-read the counterpart's materials against the ledgers — new holes surface here, not in the meeting |

Three signals are enough for a live assistant: **⚠ contradicts a fact ／ ✔ a hole just got filled ／ ＋ a new hole**.
ライブ支援の合図は3種で足りる: **⚠ 事実と矛盾／✔ 穴が埋まった／＋ 新しい穴**。

## 5. Meeting template v0 ／ 会議設計テンプレv0 との対応

| step | ledger it moves |
|---|---|
| 1. purpose in one line ／ 目的1行 | states which holes and forks close today |
| 2. re-state what we understand ／ 現状の再提示 | **facts**, read aloud so the counterpart only has to correct |
| 3. list of unknowns ／ 不明点一覧 | **holes** with `fills_by: counterpart`, in priority order |
| 4. topics and timeboxes ／ 論点と時間箱 | one hole or fork per box; overflow goes to the parking lot |
| 5. the scope line ／ 範囲の線 | **forks** about in/out — say the line out loud |
| 6. agreement and next actions ／ 合意と次アクション | forks now `decided`; new holes get an owner and a due date |

Step 2 exists because of a specific failure: the counterpart says something they already told you, and you react with surprise. Saying it first makes that structurally impossible.
2があるのは失敗の型に対応する——相手が既に伝えたことに「えっそうなんですか」と反応する事故は、**こちらが先に述べれば構造的に起きない**。

## 6. Anti-patterns ／ アンチパターン

- Putting a guess in **facts**. Guesses belong in holes, tagged.（推測を事実台帳に入れる）
- A hole with no `fills_by`.（誰が埋めるか無しの穴）
- A fork with no `recommend`.（推しの無い分岐＝丸投げ）
- Twelve `owner` forks. Re-run the test on each; most are `agent`.（人の分岐が10件超えたら分類をやり直す）
- Answering about what the counterpart said from `title` alone, without opening `source`.（title だけ読んで相手の発言を語る）
- A "cleaned-up" copy of a transcript.（逐語の聞き違いを直した版を作る）
- Hand-editing a generated view and losing it on the next render.（生成ビューを手で直す）
- A scope table with "undecided" rows that have no fork ID — assert it mechanically.（未決なのに分岐IDを持たない行）
