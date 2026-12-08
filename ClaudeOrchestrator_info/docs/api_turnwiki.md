## ループ
### ClaudeTurnWikiRunIteration[opts]
1 反復 = baseline 確定 (対象プロファイルの RBest 未設定かつ検証 Status "OK" のときのみ) → collect(層化サンプル) → maintain(Wiki Maintainer, LLM 1 呼) → propose(Skill Proposer, ReAct) → stage → validate(probe 採点) → gate → 台帳追記。gate で Accepted なら `$ClaudeTurnWikiAutoPromote` が True で Promote(+注入有効時は具現化)、False で PendingOwnerReview に保留。Rejected は staging 破棄。RBest は実際に Promote したときだけ動く。RBest が無い (probe 0 件等) と常に Rejected。
`"UseOrchestrator"->Automatic` で ClaudeOrchestrator`Workflow` 可用時は Petri net 実行(分岐は Guard 純関数、LLM は handler のみ)、不可なら直接ループ(同じ step 関数。True 指定でも不可用なら直接)。隔離検査 (I4) 違反時は `Status->"IsolationViolation"` (+"Detail") で停止。
→ `<|"Status", "Iteration", "Mode"("Direct"|"Orchestrator"), "Profile", "Traces"(件数), "Maintain", "Proposal"(Action/Name/Status/TurnsUsed), "Decision", "Validation", "Promotion"("Promoted"|"PendingOwnerReview"|None), "RBest"|>`
Status: "OK" | "NoTraces" | "NoAction" | "LLMUnavailable" | "IsolationViolation" | "CreateFailed"。Direct 経路の NoTraces / LLMUnavailable は Iteration を進めず早期 return、NoAction は Iteration を進めて Decision を持たない。Orchestrator 経路は "WorkflowId", "RunStatus" を持ち、NoAction は `Status->"OK", Decision->"NoAction"`。
Options: `"LLMFn"` -> Automatic (fn[prompt, sys]→String。既定= `$ClaudeTurnWikiLLMFn` → SourceVaultQueryLocalLLM 弱結合。明示値は検証にも使う), `"TracesFn"` -> Automatic, `"EvalFn"` -> Automatic, `"UseOrchestrator"` -> Automatic, `"MaxProposerTurns"` -> 12, `"MaxFail"` -> 5, `"MaxPass"` -> 3, `"ModelProfile"` -> Automatic (Automatic="default"=全モデル/global state、"provider:model"=そのプロファイルのトレース/RBest/ActiveSkills/検証のみ)

### ClaudeTurnWikiRun[k, opts]
最大 k 反復 (k は正整数)。RBest>=1.0 で早期終了 (論文 Algorithm 1。判定は default プロファイルの RBest)。IsolationViolation/LLMUnavailable で中断。
Options: RunIteration と同じ (`Options[ClaudeTurnWikiRun] = Options[ClaudeTurnWikiRunIteration]`)
→ 反復サマリの List

## Raw Layer
### ClaudeTurnWikiCollectTraces[opts]
層化サンプル (fail<=MaxFail + pass<=MaxPass の順、1 件 <=MaxChars 字) を採取し `raw/iter-<k>/` へ write-once 保存。原資 = 生きている ClaudeRuntime EventTrace (TraceId `rt-...`) + SourceVault llmlog (`cc-...`、Provider は "claudecode") (どちらも弱結合) / `"TracesFn"` (引数なし関数) 注入。llmlog は ClaudeEval 単発 (SessionKind=harness) を優先し、直近 `"LLMLogTranscriptLimit"` 件は `SourceVaultClaudeCodeSessionTranscript` の全文 (末尾優先で MaxChars に収める) を、残りは digest 要約を使う (transcript は 1 件 1-5s)。llmlog の分類は `$ClaudeTurnWikiFailureMarkers`。`$ClaudeTurnWikiMinTraceChars` 未満の自動採取トレースは捨てる。未検証回答の印 `"[SourceVault] ⚠"` を含む自動採取トレースは pass (良例) として採らない (fail 例としては可)。この 2 フィルタは TracesFn 注入には適用しない。
Options: `"TracesFn"`->Automatic, `"MaxFail"`->5, `"MaxPass"`->3, `"MaxChars"`->15000, `"Persist"`->True, `"LLMLogScanLimit"`->30, `"LLMLogTranscriptLimit"`->10, `"ExcludeTraceIds"`->{}, `"ModelProfile"`->All (All|"default"=全モデル、"provider:model"=そのプロファイルのみ)
→ `{<|"TraceId","Kind"("pass"|"fail"),"Task","Text","Source"("ClaudeRuntime"|"llmlog-transcript"|"llmlog"),"Provider","Model","Profile",..|>..}`

### ClaudeTurnWikiClassifyRuntimeTrace[trace] (純関数)
EventTrace を分類。修復系イベント (FatalFailure, ExecutionFailed, TransportRetryExhausted, ToolLoopBudgetExhausted, CallContractViolation, TextOnlyRepair, FormatRetry, ValidationRepairAttempt, ProviderFatalError, BudgetExhausted, ProviderFailed) または ValidationComplete の Decision=Deny (signal "ValidationDeny") が 1 つでもあれば "fail"、無くて TurnComplete/TextOnlyResponse があれば "pass"。
→ `<|"Kind"->"pass"|"fail"|"unknown", "Signals"->{..}|>`

### ClaudeTurnWikiRenderTrace[trace, maxChars:15000] (純関数)
EventTrace を LLM 向けコンパクトテキストへ (Type/Decision/Detail/Reason/ReasonClass/Outcome/TurnCount/Hint/Status/FailedPhase のみ、各値 300 字まで)。→ String

## Wiki Layer
### ClaudeTurnWikiMaintain[traces, opts]
Wiki Maintainer。LLM 1 呼び出しで JSON (create_patterns/update_patterns(patch ops)/update_index/append_log) を得て純関数適用。SourceVault`SourceVaultProvRecordTurnWikiMaintain があるときのみ来歴を記録し、記録が "Spooled" なら作成/更新パターンの隣に `<name>.evidence.json` (ActivityId, PatternEntityId, Evidence, RecordedAtUTC) を置く (弱結合)。
Options: `"LLMFn"`->Automatic, `"Iteration"`->Automatic
→ `<|"Status"("OK"|"LLMUnavailable"|"NoTraces"|"LLMFailed"|"ParseFailed"),"Created","Updated","IndexUpdated","LogAppended","FailedOps","RawKeys","Provenance"|>` (失敗時は Status と "Detail"/"RawResponse" のみ)

### ClaudeTurnWikiApplyMaintainerOutput[out, opts]
Maintainer 出力 (Association) の機械適用。create_patterns の name が既存なら上書きせず追記 (I1)。wiki/*.md への書き込みは SourceVault`SourceVaultProvRecordTurnWikiWrite があれば版を記録する (弱結合。記録失敗は書き込みに影響しない)。
→ `<|"Status"->"OK","Created","Updated","IndexUpdated","LogAppended","FailedOps"|>`
Options: `"Iteration"`->Automatic

### ClaudeTurnWikiApplyPatchOps[content, edits] (純関数)
patch ops `<|"op"->"append"|"replace"|"insert_after", "target", "content"|>` エンジン。target は既存本文の完全部分文字列 (最初の 1 箇所)。
→ `<|"Content","Applied"(件数),"Failed"(op の List)|>`

### ClaudeTurnWikiAppendSkillImpact[entry]
skill-impact 台帳 (md+jsonl) への機械追記。キー: "Outcome","Action","Name","Score","RBest","Rationale","Iteration","Content","Edits" 等。却下案の全文も残る (I2)。→ `<|"Status"->"OK"|>`

### ClaudeTurnWikiSkillImpact[] → String
台帳 md テキスト ("" if absent)。

## Skill Layer
### ClaudeTurnWikiParseProposal[assoc] → Association (純関数)
Skill Proposer 提案の検証/正規化。入力キー: "action"("create"|"patch"|"no_action"), "name", "skill_md", "edits", "purpose_md", "rationale" (action/name/skill_md/edits/purpose_md は "Action"/"Name"/"SkillMD"/"Edits"/"PurposeMD" も可)。Name は `[a-z0-9_-]` に正規化。不完全なら `Action->"no_action", Status->"Invalid"`。
→ `<|"Action","Name","SkillMD"|"Edits","PurposeMD","Rationale","Status"("OK"|"Invalid")|>`

### ClaudeTurnWikiPropose[opts]
Skill Proposer。ReAct 型クライアント側ツールループ (read_file = wiki/traces/skills 限定サンドボックス + finish)。skill-impact を先に読み、却下済み案を繰り返さない。堂々巡り/parse 失敗ガードつき。traces/ は現 Iteration の raw のみ。
Options: `"LLMFn"`->Automatic, `"MaxTurns"`->12, `"MaxFileChars"`->16000, `"TaskSummary"`->Automatic, `"ModelProfile"`->Automatic
→ `<|"Action"->"create"|"patch"|"no_action", "Name", "SkillMD", "PurposeMD", "Edits", "Rationale", "Status"("OK"|"Invalid"|"LLMUnavailable"|"LLMFailed"|"ParseFailed"|"LoopGuard"|"UnknownTool"|"Exhausted"), "TurnsUsed"|>`

### ClaudeTurnWikiApplyProposal[proposal, profile:Automatic]
staging/ へ候補適用 (本番 skills/ 不干渉)。Action は "create"|"patch"|"transfer"。profile が Automatic なら proposal の "Profile" を使う。候補 = そのプロファイルの active スキル + 提案。
→ `<|"Status"("Staged"|"NoSuchSkill"|"PatchFailed"|"NoAction"),"Name","CandidateSkills","Profile","Failed"|>`

### ClaudeTurnWikiValidate[opts]
probe 群で skill set を採点 (Score = pass 数/probe 数)。probe 0 件 → `Status->"NoProbes"`, `Score->Missing["NoProbes"]` (昇格不可)。既定 EvalFn = 手順書注入 1 発 LLM 回答への Expected 包含判定 (大小文字無視、Expected が List なら全包含)。EvalFn は True=pass / False=fail / 他=error。
検証 LLM = 明示 "LLMFn" > `$ClaudeTurnWikiProfileLLMFns[profile]` > `$ClaudeTurnWikiLLMFn` > 既定ローカル LLM。
Options: `"Skills"`->Automatic(=active of profile; `<|name->SKILL.md|>`), `"Probes"`->Automatic, `"EvalFn"`->Automatic (fn[probe, skillsText]), `"LLMFn"`->Automatic, `"ModelProfile"`->Automatic
→ `<|"Status"("OK"|"PartialError"|"NoProbes"),"Score","Passed","Failed","Runs"({<|ProbeId,Result,Detail|>..}),"Profile"|>` (NoProbes 時は Status/Score/Runs のみ)

### ClaudeTurnWikiGateDecision[candScore, rBest] (純関数)
数値同士の厳密な `>` のみ "Accepted"。それ以外は "Rejected" (fail-closed)。

### ClaudeTurnWikiPromote[name, skillMD, purposeMD, score, meta:<||>]
前版を archive → skills/ へ設置 (purposeMD が "" なら PURPOSE.md は書かない) → staging 消去 → state (ActiveSkills/RBest) 更新 → 注入具現化 (`$ClaudeTurnWikiInjectionEnabled` が True のときのみ)。meta に `<|"Profile"->key|>` で名前付きプロファイル昇格。score が数値でなければ RBest は維持。
→ `<|"Status"->"Promoted","Name","Profile","ArchivedPrevious"(True|False),"RBest"|>`

### ClaudeTurnWikiReject[name]
候補 (staging) 破棄。wiki は不変。→ `<|"Status"->"Rejected","Name"|>`

### ClaudeTurnWikiRollbackSkill[name, profile:Automatic]
手順書のみロールバック。default プロファイルで archive があれば最新の前版を復元、無ければ非活性化。RBest は Missing に戻し次反復で再ベースライン。wiki は不変 (I3)。名前付きプロファイル指定時は非活性化のみ (ファイルは共有のため内容復元は default の操作)。非活性化後どのプロファイルでも非活性なら `skills/<name>/` を削除し具現化も除去、他で活性なら具現化の models を絞り直す。台帳 Outcome "RolledBack"。
→ `<|"Status"("RolledBack"|"Deactivated"|"ArchiveUnreadable"),"Name","Profile","RestoredVersion"|>`

### ClaudeTurnWikiActiveSkills[profile:Automatic]
→ `<|name -> SKILL.md content, ..|>`

### ClaudeTurnWikiTransferSkill[name, toProfile, opts]
既存スキルを別プロファイルで検証し、そこの RBest を上回るときだけ昇格 (cross-model transfer。台帳 Action "transfer")。toProfile は "provider:model" / {provider, model}。Accepted 時の扱いは通常ゲートと同じ (AutoPromote False なら保留)。
→ `<|"Status"("OK"|"NoSuchSkill"|"AlreadyActive"),"Name","Profile","From"(元の活性プロファイル List),"Baseline","Decision","Validation","RBest"|>`
Options: `"LLMFn"`->Automatic, `"EvalFn"`->Automatic

## オーナー承認 (A-6, 2026-11-09)
`$ClaudeTurnWikiAutoPromote` が False (既定) のとき、ゲート Accepted の候補は `pending-review.json` (root 直下) に SKILL.md 本文・スコア・profile ごと保存され、台帳には Outcome "Accepted" / `Promotion->"PendingOwnerReview"` で記録される。staging が消えても昇格できる。保留は name がキー (同名の新候補は上書き)。

### ClaudeTurnWikiPendingReviews[] → {Association..}
保留中候補 (Status PendingOwnerReview) の一覧。`Name, Status, Profile, Score, RBest, Iteration, StagedAt, Action, Rationale, SkillMD, PurposeMD`。

### ClaudeTurnWikiApprovePending[name]
オーナー操作。保存済み SKILL.md/スコア/profile で `ClaudeTurnWikiPromote` を実行し、保留から除去、台帳に Outcome "Promoted" / Action "owner-approve" を追記。NBAccess の承認ヘッドとして登録される ([NBAccess](https://github.com/transreal/NBAccess))。
→ Promote の戻り値 + `"OwnerApproved"->True` | `<|"Status"->"NotPending","Name"|>`

### ClaudeTurnWikiRejectPending[name]
保留候補を破棄 (staging 消去、台帳 Outcome "Rejected" / Action "owner-reject")。wiki は不変。
→ `<|"Status"->"Rejected","Name","OwnerRejected"->True|>` | `<|"Status"->"NotPending","Name"|>`

## Probes (validation split 相当)
### ClaudeTurnWikiAddProbe[probe] / ClaudeTurnWikiAddProbe[task, expected]
probe = `<|"ProbeId","Task","Expected","Kind"|>` を probes/ に保存 (ProbeId 省略時はハッシュから生成)。`[task, expected]` は Kind "contains"。Expected 無し probe は pass 扱い。→ `<|"Status"->"OK","ProbeId"|>`

### ClaudeTurnWikiProbes[] → {Association..}
保存済み probe 一覧。

### ClaudeTurnWikiProbeFromTrace[trace] (純関数)
トレースから雛形生成 (Expected は `Missing["FillMe"]` でユーザーが確定、"OriginTraceId" 付き)。→ Association

## 注入 (I4)
active スキルを `<directive root>/rules/evolved-turn-<name>.md` (Claude Directives) として具現化し `ClaudeDirectives`$ClaudeAlwaysOnRules` へ登録する (single 経路は always-on ルールしか届かないため。106 ルール前例)。具現化されるのは SKILL.md 本文のみ — PURPOSE.md/パターン/台帳は決して注入されない。ロード時に既採用分を自動復元 (`$ClaudeTurnWikiAutoWire`。注入無効なら何もしない)。
具現化は skill ごとに次の順で検査し、失敗した skill は具現化されない (内部 Status):
1. I4 隔離検査 → "IsolationViolation"
2. SourceVault_integrity.wl があれば LoadVerify (基準ハッシュ照合)。不一致・未認可は "LoadVerifyDenied"。検査の例外/Failure も `SourceVault`$SourceVaultIntegrityLoadVerifyEnforce` が True なら配布停止。integrity 未ロードや SKILL.md 欠落は、Enforce が True かつ `$SourceVaultIntegrityBaselineAsAuthorization` が False の厳格設定でのみ停止。
3. Claude Directives は公開リポジトリと cloud モデルへ PrivacyLevel 0.0 として出るため、本文を書き込み前に `ClaudeDirectives`ClaudeDirectivesPrivacyLintText` に通す (2026-11-07)。違反 (実ユーザー名入りパス・マシン名・SourceVault の実 ID・メールアドレス・秘密の値など) があれば書かずに "PrivacyBlocked"。正準ルートへ書くときに lint 関数が無ければ書かない (fail-closed)。`$ClaudeTurnWikiDirectiveRootOverride` 指定時 (テスト用) だけは lint 不在でも書く。
Summary 投影は先頭 400 字に切り詰めるため、Proposer は必須事項を冒頭に凝縮する規約 (プロンプトで強制)。

### ClaudeTurnWikiWireInjection[]
全プロファイルの active スキルを直近採用分優先で `$ClaudeTurnWikiMaxActiveSkills` まで具現化。冪等・defensive。`$ClaudeTurnWikiInjectionEnabled` が False (既定) なら何もしない。上記検査で落ちた skill は "Skipped" に入る。
→ `<|"Status"->"OK","Wired","Skipped"|>` | `<|"Status"->"Disabled"|"DirectivesNotLoaded"|>`

### ClaudeTurnWikiUnwireInjection[]
全 evolved-turn-* ルールと登録を除去しキャッシュ無効化。
→ `<|"Status"->"OK","Removed"|>` | `<|"Status"->"DirectivesNotLoaded"|"NoDirectiveRoot"|>`

### ClaudeTurnWikiInjectionStatus[]
→ `<|"Status"("OK"|"DirectivesNotLoaded"|"NoDirectiveRoot"),"Materialized","Registered"|>`

## 定期維持 tick (観測モードの自動化)
### ClaudeTurnWikiMaintainTick[opts]
service heartbeat から呼ばれる定期ステップ = **Collect (watermark で未消費トレースのみ、全モデル) + Maintain** だけ。提案・ゲート・手順書変更は行わず Iteration も進めない (パターン集だけが育つ)。ガード順: 永続 AutoMaintain フラグ (`"Force"->True` で無視) → 最小間隔 (`MaintainIntervalSeconds`, 既定 6h。Force で無視) → 排他ロック `locks/maintain-tick.lock` (対話/service カーネルの同時実行防止。`"LockStaleSeconds"` 超の stale は奪う) → LLM 可用性 (`"AvailabilityFn"` 引数なし関数。Automatic = LLMFn 明示なら常に可、次に `ClaudeCode`ClaudeBackendAvailableQ`、次に SourceVault の /v1/models 照会 ([SourceVault_mining](https://github.com/transreal/SourceVault_mining))、いずれも無ければ軽量 ping)。
**LLM 可用性はロックを取る前に見る** (2026-12-08)。tick は複数の PC の service が同じ Dropbox の root で回すので、LLM が使えなかったことは共有の watermark に書かず、その PC の記録 `<root>/machines/<PC>.json` (書き手はその PC だけ) にだけ書く。その PC だけが `"UnavailableBackoffSeconds"` (既定 = MaintainIntervalSeconds) の間待ち、ほかの PC は待たない (旧版は共有の最終 tick 時刻を進めたため、LLM の無い PC が 6 時間の枠を取り、LM Studio のある PC が止まっていた)。その PC で LLM が使えた tick はその PC の待ちを解く。ロックを取ったあとで watermark を読み直し、その間に別の PC が tick を済ませていたら走らない (`"Scope"->"AfterLock"`)。
消費済みマークは Maintainer 成功時のみ (失敗分は次回再挑戦、上限 2000 件)。共有の最終 tick 時刻は NoNewTraces/失敗でも毎回更新 (LLM 連打防止)。**毒トレースガード**: 同一トレース集合で連続 `$ClaudeTurnWikiMaxFailStreak` 回失敗したら消費済みにして "GaveUp" (watermark の FailStreak/FailSetKey)。
AutoLevel が True なら Advice+Apply も行う。
JSON は `Developer`ReadRawJSONString` 優先 (ImportString RawJSON は日本語で失敗する)。
→ `<|"Status"("OK"|"GaveUp"|"LLMFailed"|"ParseFailed"|..), "Traces", "Maintain", "Consumed", "FailStreak", "Levels"(AutoLevel 無効なら <|"Status"->"Disabled"|>)|>`
早期 return: `<|"Status"->"Disabled"|"NoNewTraces"|>`, `<|"Status"->"LLMUnavailable","Machine"|>`, `<|"Status"->"IntervalNotElapsed","NextInSeconds"|>` (この PC だけの待ちなら `"Scope"->"Machine","Reason"->"LLMUnavailable","Machine"`、ロック後の読み直しなら `"Scope"->"AfterLock"`), `<|"Status"->"Locked","Acquired"->False,"Holder",..|>`
Options: `"Force"`->False, `"LLMFn"`->Automatic, `"TracesFn"`->Automatic, `"AvailabilityFn"`->Automatic, `"MinIntervalSeconds"`->Automatic, `"UnavailableBackoffSeconds"`->Automatic (= 最小間隔), `"MaxFail"`->5, `"MaxPass"`->3, `"LockStaleSeconds"`->1800

### ClaudeTurnWikiSettings[]
設定は `<root>/settings.json` に永続化 (Dropbox 共有なので対話カーネルで ON にした値を headless の service カーネルがそのまま読む)。
→ `<|"AutoMaintain"(既定 False),"MaintainIntervalSeconds"(既定 21600),["AutoLevel"],..|>`

### ClaudeTurnWikiSetAutoMaintain[flag] / ClaudeTurnWikiSetAutoMaintain[flag, intervalSeconds]
フラグ (正数なら最小間隔も) を永続化。claudecode パレット設定欄の「Wiki: 自動維持/手動」トグル (Paid API と api.md の間) はこれを呼ぶ薄いミラー。→ `<|"AutoMaintain","MaintainIntervalSeconds"|>`

### ClaudeTurnWikiAutoMaintainQ[] → True|False
永続 AutoMaintain フラグ。

### ClaudeTurnWikiMaintainTickStatus[]
→ `<|"AutoMaintain","IntervalSeconds","LastTickAtUTC","TickCount","ConsumedTraces","LastResult","Lock","Machine","Machines"|>`。`"LastResult"` は共有の watermark の値 (LLMUnavailable はここに出ない)。`"Machine"` はこの PC の鍵 (`$MachineName` を小文字にしたもの)、`"Machines"` は PC ごとの記録 `<|PC -> <|"LastResult","LastUnavailableAtUTC","UnavailableCount","LastAvailableAtUTC","UpdatedAtUTC",..|>|>`。

### service heartbeat への登録 (SourceVault_servicemanager.wl)
[SourceVault_servicemanager](https://github.com/transreal/SourceVault_servicemanager) の `SourceVaultServiceMain` heartbeat ループが `$SourceVaultTurnWikiTickIntervalSeconds` (既定 600s = 判定周期のみ) ごとに `ClaudeTurnWikiMaintainTick["MaxFail"->3,"MaxPass"->2]` を `iSMSafeHook` (TimeConstrained 720s = LLM timeout 480s + 採取/適用) で呼ぶ。実際の発火は settings.json 側の AutoMaintain / MaintainIntervalSeconds (既定 6h) が決める二段構え (Cane anomaly と同型)。起動直後は 1 周期遅らせる (heartbeat 停止→watchdog 誤再起動の前例)。結果は `heartbeat.json` の `"TurnWiki"->{LastTickAtUTC, LastStatus}` と service log `TurnWikiMaintainTick` (Disabled/IntervalNotElapsed/NoNewTraces は記録しない) に出る。
service カーネルの `run.wls` に `SourceVault_mining.wl` (既定 LLM と /v1/models プローブの所有元) と `ClaudeOrchestrator_turnwiki.wl` を単体 load するよう追加した (`iGenRunWls`)。**ロード列は StartService 時にしか再生成されないので、反映には `SourceVaultStartMCP["RestartService" -> True]` が必要** (`SourceVaultRestartService` は serviceId 引数必須の低レベル API。引数なしで呼ぶと未評価で返る)。注意: Maintainer の local LLM 呼び出し (timeout 480s) の間 heartbeat が止まるため、その数分間は health が Stale と出うる。

## モデルプロファイル (v0.2, 2026-09-08)
WikiSkill の知見 (進化スキルはモデル間で転移するが、どのスキルが効くか・どれだけ明示が要るかはモデル次第) を **プロファイル "provider:model"** 単位の状態で実装。従来のトップレベル RBest/ActiveSkills/Iteration は "default" プロファイル (全モデル・フィルタ無し) としてそのまま生きる (後方互換)。スキルファイルは全プロファイル共有で、違うのはどれが活性か。
- profile 引数は "provider:model" (小文字化される) / {provider, model} / トレース Association。Automatic/None/All/"" は "default"。
- トレースに `Provider` / `Model` / `Profile` が付く。runtime トレースは `ProviderQueried` イベント (claudecode adapter → ClaudeRuntime, 2026-09-08)、llmlog は transcript の assistant `Model` (SourceVault_llmlog が持ち上げ) → digest の `Models` の順。
- `ClaudeTurnWikiCollectTraces` / `RunIteration` / `Validate` / `Propose` に `"ModelProfile"`。key 指定時: そのプロファイルのトレースだけ採取、RBest/ActiveSkills はそのプロファイル、検証は `$ClaudeTurnWikiProfileLLMFns[key]` (登録があればそのモデルで probe に答える)。
- `ClaudeTurnWikiPromote[..., <|"Profile"->key|>]` / `ClaudeTurnWikiRollbackSkill[name, key]` (名前付きプロファイルの rollback = そのプロファイルでの非活性化)。
- 具現化 rule は `tier: evolved` と `models:` (活性なプロファイル列。default で活性/未昇格なら models 行なし=全モデル) を持ち、ClaudeDirectives はそのモデルにだけ注入する (`ClaudeDirectiveRuleAppliesToModelQ`)。
- `ClaudeTurnWikiTransferSkill[name, toProfile]` = 論文の cross-model transfer。

### ClaudeTurnWikiProfileKey[provider, model] / ClaudeTurnWikiProfileKey[trace] → String
正準キー `"provider:model"` (小文字、不明部分は "unknown"、両方不明なら "unknown")。

## 適応 DirectiveLevel (v0.2)
ClaudeDirectives の DirectiveLevel (Minimal/Standard/Full = モデルがどれだけ明示指示を要るか) を失敗記録から調整する。LLM 不使用の純算術。閾値は `$ClaudeTurnWikiLevelPolicy`。

### ClaudeTurnWikiDirectiveLevelAdvice[opts]
プロファイルごと ("default"/"unknown" は除外) に Escalate (失敗率高、1 段上) / Deescalate (十分な件数で失敗率低、1 段下。ただし能力表の baseline より下げない) / Keep。
→ `{<|"Profile","Provider","Model","Traces","Fails","FailRatio","Current","CurrentSource","Base","Advised","Change","Reason"|>..}`
Options: `"Traces"` -> Automatic (raw ストア) | list

### ClaudeTurnWikiApplyDirectiveLevels[advice:Automatic, opts]
Change が "Keep" 以外を `<root>/directive-levels.json` に永続化 (Dropbox 共有) + `ClaudeDirectives`ClaudeSetDirectiveLevelOverride` + 台帳に `LevelChanged` 追記。ロード時と適用時に resolver フック (`ClaudeDirectives`$ClaudeDirectiveLevelResolver`) を登録するので、別カーネルでも永続値が効く。
→ `<|"Status"("NoChange"|"DryRun"|"OK"),"Applied","Levels"("OK" のみ)|>`
Options: `"DryRun"` -> False

### ClaudeTurnWikiDirectiveLevels[] → Association
永続値の読み出し (profile -> `<|"Level","Previous","At","Reason","Change"|>`)。

### ClaudeTurnWikiSetAutoLevel[flag]
settings.json の AutoLevel を永続化 (True なら維持 tick が Advice+Apply も行う)。→ `<|"AutoLevel"|>`

### ClaudeTurnWikiAutoLevelQ[] → True|False
永続 AutoLevel フラグ。

## View (core/View 対, v0.2)
core = List[Association] (連鎖可能・上限なし)、View = `Pane[Dataset]` (`$ClaudeTurnWikiViewMaxRows` まで、超過分は「... N more」表示、0 件は "(no entries)")。

### ClaudeTurnWikiLedger[opts]
skill-impact 台帳 (jsonl、新しい順): At, Iteration, Profile, Outcome, Action, Name, Score, RBest, Rationale, Promotion (2026-11-09 以降の Accepted 行のみ "Promoted"|"PendingOwnerReview"、他は Missing), Content, Edits。→ {Association..}
Options: `"Profile"`->All|key, `"Outcome"`->All|"Accepted"|"Rejected"|"NoAction"|"RolledBack"|"LevelChanged"|"Promoted", `"Limit"`->All|n

### ClaudeTurnWikiLedgerView[opts]
Ledger の View (各行に SKILL.md を開くボタン)。Options: Ledger と同じ

### ClaudeTurnWikiLog[opts]
Wiki Maintainer の進化ログ (logs.md) を `## <iso> iteration k` 単位に構造化 (新しい順)。→ `{<|"At","Iteration","Text"|>..}`
Options: `"Limit"`->All|n

### ClaudeTurnWikiLogView[opts]
Log の View。Options: Log と同じ

### ClaudeTurnWikiTraces[opts]
raw トレースのメタ (本文なし)。→ `{<|"TraceId","Iteration","Kind","Provider","Model","Profile","Source","Task"(冒頭 120 字),"Chars","File"|>..}`
Options: `"Iteration"`->All|k, `"Profile"`->All|key, `"Kind"`->All|"pass"|"fail"

### ClaudeTurnWikiTracesView[opts]
Traces の View。SourceVault`SourceVaultPrivateView があれば PL 0.75 の private view で包む (Task 抜粋は notebook 内容を含みうるためローカル表示限定)。Options: Traces と同じ

### ClaudeTurnWikiProfiles[]
→ `{<|"Profile","Provider","Model","RBest","ActiveSkills","Traces","Fails","FailRatio","DirectiveLevel","LevelSource","LastLedgerAt","LedgerEntries","Iteration"|>..}` ("default" は全トレース集計で DirectiveLevel は `Missing["AllModels"]`)

### ClaudeTurnWikiProfilesView[]
Profiles の View。

### ClaudeTurnWikiTimelineView[]
台帳の検証 Score と RBest を時系列に (DateListPlot、プロファイル別。Score 無しなら notice)。

### ClaudeTurnWikiDashboard[]
status, profiles, ledger, log, timeline, directive levels を 1 枚に。

## raw 修復 (v0.2)
### ClaudeTurnWikiRepairRawEncoding[opts]
9/8 以前の raw トレースは `ExportString["RawJSON"]` (ISO-8859-1 バイト列) を UTF-8 ストリームに書いて二重符号化していた (23 件中 18 件が文字化け)。二重符号化 (全コード <256 かつ UTF-8 として復号可能) の Task/Text だけを復号し直す。JSON 書き出しのフォールバックも `ExportByteArray`→UTF-8 に修正済。
→ `<|"Scanned","Repaired","DryRun","Files"|>`
Options: `"DryRun"` -> False

## 状態・診断
### ClaudeTurnWikiInitialize[]
ワークスペース作成 (raw/wiki(patterns)/skills/staging/archive/probes + seed ファイル。冪等)。→ `<|"Status","Root","Ensured"|>`

### ClaudeTurnWikiStatus[]
→ `<|"Root","Iteration","RBest","ActiveSkills","Profiles"(key -> <|RBest, ActiveSkills|> の List),"Patterns","Probes","Isolation","Injection","AutoMaintain","AutoLevel","DirectiveLevels"|>`

### ClaudeTurnWikiState[]
永続ループ状態 (RBest/Iteration/ActiveSkills/Profiles/UpdatedAt)。RBest 未設定は Null。→ Association

### ClaudeTurnWikiCheckIsolation[]
I4 隔離検査 (TurnWiki root と directive root が互いを含まないこと。directive root 不明なら OK)。違反時は RunIteration が IsolationViolation で停止。→ `<|"OK","Detail"|>`

## 設定変数
### $TurnWikiVersion
型: String, 初期値: "0.2 (2026-09-08)"
実ロードマーカー。

### $ClaudeTurnWikiRoot
型: Automatic|String, 初期値: Automatic (= `<package dir>/Claude TurnWiki`)
ワークスペース root の上書き。

### $ClaudeTurnWikiLLMFn
型: Automatic|Function, 初期値: Automatic
fn[prompt, sys]→String|Missing。既定 LLM (SourceVaultQueryLocalLLM) を上書き。

### $ClaudeTurnWikiLLMTimeout
型: Integer(秒), 初期値: 480
既定ローカル LLM 呼び出しの timeout (27B は ~12 tok/s、Maintainer JSON が 1500 トークン超で 180s だと切断された)。

### $ClaudeTurnWikiMaxActiveSkills
型: Integer, 初期値: 3
WireInjection で同時具現化する上限。

### $ClaudeTurnWikiFailureMarkers
型: {String..} (regex), 初期値: {"SyntaxError", "RepairRequest", "ValidationRepair", "\\$Failed", "FatalFailure", "ExecutionFailed", "TransportRetryExhausted", "CallContractViolation", "ToolLoopBudgetExhausted"}
llmlog 分類正規表現。

### $ClaudeTurnWikiMinTraceChars
型: Integer, 初期値: 200
自動採取トレースの最小文字数 (TracesFn 注入は対象外)。

### $ClaudeTurnWikiAutoWire
型: Boolean, 初期値: True
ロード時に採用済みスキルを再登録。

### $ClaudeTurnWikiInjectionEnabled
型: Boolean, 初期値: False (2026-11-09 以降。02 v1.2 A-6 / P0-16)
Promote/Rollback/Wire による directive 具現化のゲート。昇格がオーナー操作として完結するまで OFF。注入するには明示的に True。

### $ClaudeTurnWikiAutoPromote
型: Boolean, 初期値: False (2026-11-09)
ゲート Accepted の扱い。False: PendingOwnerReview に保留し `ClaudeTurnWikiApprovePending` / `ClaudeTurnWikiRejectPending` で処理。True: 旧挙動 (即 `ClaudeTurnWikiPromote`。テストや自動昇格を許容するオーナー向け)。

### $ClaudeTurnWikiMaxFailStreak
型: Integer, 初期値: 3
tick の毒トレースガード閾値 (到達で "GaveUp")。

### $ClaudeTurnWikiDirectiveRootOverride
型: Automatic|String, 初期値: Automatic
テスト用。本番は `ClaudeDirectives`ClaudeResolveDirectiveRoot`。

### $ClaudeTurnWikiProfileLLMFns
型: Association (profileKey -> fn[prompt, sys]), 初期値: <||>
そのプロファイルのモデルで probe に答えさせる検証用 LLM。無いプロファイルは既定 LLM。probe は PL 0 前提なので cloud プロファイルには利用者が cloud fn を登録してよい。

### $ClaudeTurnWikiLevelPolicy
型: Association, 初期値: <|"MinTraces"->6, "EscalateFailRatio"->0.4, "DeescalateFailRatio"->0.1, "DeescalateMinTraces"->12|>
適応 DirectiveLevel の閾値。

### $ClaudeTurnWikiViewMaxRows
型: Integer, 初期値: 25
...View 関数の描画行上限 (core は無制限)。

## 検証
- headless: `wolframscript`/`wolfram.exe -noinit -noprompt -script` で `test codes/ClaudeOrchestrator_turnwiki_test.wl` (117 checks、密閉 temp root + mock LLM。実ストア/実 directives 不干渉)。
- 実 LLM は LM Studio (SourceVaultQueryLocalLLM) が既定 = トレース内容を cloud に出さない。cloud 利用は "LLMFn" 明示注入。SourceVaultQueryLocalLLM は `reasoning_effort: "none"` を送る (2026-09-02 実測: qwen3.8-27b は `enable_thinking: false` を無視して思考を数分続け、480s でも JSON に達しなかった。none 指定で 14s)。独自 "LLMFn" を注入するときも思考を切ること。