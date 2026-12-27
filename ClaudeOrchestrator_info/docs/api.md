# ClaudeOrchestrator API リファレンス

ClaudeRuntime (単一エージェント実行核) の上に乗る、タスク分解・並列 worker 配車・artifact 収集・reduction・single-committer commit の多エージェントオーケストレーション層。

設計上の不変条件: (1) ClaudeRuntime は 1 agent kernel のまま、(2) 並列 worker は artifact producer 限定 (NotebookWrite 禁止)、(3) 実 notebook への書き込みは single committer のみ、(4) worker 間共有は明示的 artifact/JSON/Association のみ、(5) EvaluationNotebook[] / CreateNotebook[] は deny。

依存: [ClaudeRuntime](https://github.com/transreal/ClaudeRuntime), [claudecode](https://github.com/transreal/claudecode), [NBAccess](https://github.com/transreal/NBAccess) (file_contents handler から NBFileImport/NBFileExport を弱呼び出し)。
companion 自動ロード (3): [ClaudeOrchestrator_workflow](https://github.com/transreal/ClaudeOrchestrator_workflow) (workflow engine 本体、eager ロード), [ClaudeOrchestrator_observability](https://github.com/transreal/ClaudeOrchestrator_observability), [ClaudeOrchestrator_promptworkflow](https://github.com/transreal/ClaudeOrchestrator_promptworkflow)。※ `ClaudeOrchestrator_stategraph` は deprecated (ClaudeStateGraph` 互換 alias 層、実ロジックは workflow engine に吸収済み) で既定ロードなし (`Global`$ClaudeOrchestratorEnableStateGraphCompat = True` をロード前に設定するとオプトイン可)。`Global`$ClaudeOrchestratorDisablePromptWorkflowAutoLoad = True` で promptworkflow 自動ロードを抑止可。

ロード: `Block[{$CharacterEncoding = "UTF-8"}, Get["ClaudeOrchestrator.wl"]]`

## TaskSpec / Artifact データ構造
TaskSpec (Association): `"TaskId"`, `"Role"`, `"Goal"`, `"Inputs"`, `"Outputs"`, `"Capabilities"`, `"DependsOn"`, `"ExpectedArtifactType"`, `"OutputSchema"`。
Artifact (Association): `"ArtifactType"`, `"Payload"` (内部に `"HeldExpr"` を持ちうる), `"Sources"` など。Role は `$ClaudeOrchestratorRoles` の値。

## Planning フェーズ
### ClaudePlanTasks[input, opts]
親タスク input を TaskSpec DAG に分解する。
→ `<|"Tasks" -> {taskSpec, ...}|>`
Options: Planner -> Automatic (プランナー関数 fn、Automatic は mock), MaxTasks -> 10

### ClaudeValidateTaskSpec[taskSpec] → Association
TaskSpec の妥当性を検証。→ `<|"Valid"->True/False, "Errors"->{...}|>`

## Spawn / Artifact フェーズ
### ClaudeSpawnWorkers[tasks, opts]
依存順に worker runtime を起動し各 task の artifact を収集 (直列/順次)。
→ `<|"Artifacts"-><|taskId->artifact,...|>, "Failures"->{...}, "Status"->"Complete"|"Partial"|"Failed"|>`
Options: WorkerAdapterBuilder -> fn (Role->TaskSpec を受け adapter を返す), MaxParallelism -> 1 (現状 1)

### ClaudeCollectArtifacts[spawnResult] → Dataset
spawnResult["Artifacts"] を Dataset として返す (ノートブック確認用)。

### ClaudeValidateArtifact[artifact, outputSchema] → Association
artifact の payload が OutputSchema を満たすか検証。→ `<|"Valid"->True/False, "Errors"->{...}|>`

### ClaudeReduceArtifacts[artifacts, opts]
複数 artifact を統合し中間成果物 (ReducedArtifact) を返す。
→ `<|"ArtifactType"->"Reduced", "Payload"->..., "Sources"->...|>`
Options: Reducer -> Automatic (artifacts を受け ReducedArtifact を返す fn、または Automatic)

## Commit フェーズ
### ClaudeCommitArtifacts[targetNotebook, reducedArtifact, opts]
single committer runtime を起動し reducedArtifact を target notebook に反映。committer の HeldExpr 内 EvaluationNotebook[]/CreateNotebook[] 参照は targetNotebook へ ReplaceAll で書換えられる。
→ `<|"Status"->"Committed"|"Failed"|"RolledBack", "Mode"->..., "Details"->...|>`
Options: CommitterAdapterBuilder -> Automatic, CommitMode -> "Direct" ("Transactional" は shadow buffer に書いて verify/flush、失敗時 target 無変更で rollback), Verifier -> Automatic (fn[buffer, cells] -> True/False)

失敗/不十分時は CommitSafety 統合 (下記) が 3rd-tier fallback として payload を Markdown 解析し Cell list を生成、target notebook へ書込む。

## オーケストレーション (同期)
### ClaudeRunOrchestration[input, opts]
Planning -> Spawn -> Reduce -> (optional) Commit の全フェーズを直列実行。
→ 4 フェーズの結果を束ねた Association
Options: TargetNotebook -> (Commit するなら指定), Planner, WorkerAdapterBuilder, Reducer, CommitterAdapterBuilder, MaxTasks, MaxParallelism, Confirm -> False, QueryFunction -> Automatic, Model -> Automatic (Planner/Worker/Reducer/Committer に伝播)
Model を指定し QueryFunction が Automatic のとき、Planner/Worker/Reducer は claudecode の ClaudeQuerySync[prompt, Model -> m] を呼ぶ wrapper を使う。wrapper は送信前に claudecode の ClaudeLocalLLMAccessCheck (定義があるときのみ。PL は 1.0 とみなす) で LAN 上のローカル LLM へ送ってよいかを確かめ (クラウドと localhost は素通り)、止められたら LLM 応答の代わりに "Error: ..." 文字列を返す。
例: `ClaudeRunOrchestration["スライド3枚生成", TargetNotebook -> nb, MaxTasks -> 5]`

### ClaudeContinueBatch[runtimeId, batchInstructions, opts]
単一 runtime セッションを維持したまま batchInstructions の prompt を ClaudeContinueTurn で順次投入 (notebook 共有問題回避の現実解)。
→ `{<|"Index"->i, "Prompt"->..., "Result"->...|>, ...}`
Options: WaitBetween -> Quantity[1, "Seconds"]

## オーケストレーション (非同期)
### ClaudeRunOrchestrationAsync[input, opts]
Plan->Spawn->Reduce->Commit を DAG コールバックチェーンで非同期実行し orchJobId を即座に返す (フロントエンドをブロックしない)。opts は ClaudeRunOrchestration と同じ。
→ orchJobId
Plan / Worker / Reduce は DAG の sync ノードとして共有 tick の中で起動される。Planner / WorkerAdapterBuilder / Reducer が "LLM" (worker は JSONRetryMax -> 1 のときのみ) なら、LLM 呼び出しは起動だけして tick を戻す deferred 経路で行い、完了は後の tick でポーリングして回収する。2026-11-06 修正: それ以前は CLI プロセスが実際には起動されず毎回同期版に落ちていたため、claude CLI の呼び出しが tick の中で worker の数だけ順に走り、その間カーネルが FrontEnd に応答できず FE が固まることがあった。
Commit は CommitterAdapterBuilder -> Automatic で committer のモデル (Model、Automatic なら $ClaudeModel) が claude CLI 用の指定なら、基底 adapter の QueryProviderAsync で問い合わせを非同期にし、完了を後の tick で回収する (基底が QueryProviderAsync を持たなければ同期)。LM Studio / API モデルの committer は従来どおり同期。
Verbose -> True で Model を指定すると、deferred 経路と同期の QueryFunction wrapper のどちらを使うかを表示する。
Plan / Worker / Reduce を deferred にするのは、同期版でも同じモデルに同じ送り方をしていた場合だけ:
- claude CLI (StartProcess で起動): Model -> {"claudecode", m} のとき (QueryFunction の指定に関係なく。起動の間だけ $ClaudeModel を m に束縛し CLI の --model に反映)、または Model と QueryFunction がともに Automatic で $ClaudeModel が CLI 用の指定 (Automatic / 文字列 / {"claudecode", m}) のとき。
- CLI 以外 (claudecode の runtime adapter の QueryProviderAsync で起動): ローカル LLM (lmstudio / llamacpp / freetoken)、zai、kimi、ツールループが有効な openai。Model (Automatic なら起動時の $ClaudeModel) がこれに当たり QueryFunction が Automatic のとき、ClaudeRunOrchestrationAsync を評価した時点 (前面評価) で同じモデル用の adapter を作っておき、tick からはそれで起動する。送る前の検査は同期版と同じで、課金 API なら評価したノートブックで課金 API が許可されていること、LAN 上のローカル LLM なら ClaudeLocalLLMAccessCheck (PL 1.0) を通ること。満たさなければ同期版。
- Model と QueryFunction が Automatic で、A4ResolveQueryFnForRole が既定とは別のモデルへ振る role の worker (既定では Explore / Verify): そのモデルが上の「CLI 以外」に当たれば、role 用の adapter を同じく前面評価の間に作り、同じ検査をして非同期で送る。
- それ以外は従来どおり同期版 (tick の中で完了まで待つ): anthropic、ツールループ無しの openai、文字列の Model、QueryFunction の明示。adapter やプロンプトが組めない、プロセスが起動しないなど deferred の起動に失敗したときも同期版に落ちる。

### ClaudeOrchestrationStatus[orchJobId] → Association
ジョブの現在状態。→ `<|"Status"->"Planning"|"Spawning"|"Reducing"|"Committing"|"Done"|"Failed", "Phase"->..., "ElapsedSecs"->..., "PlanJobId"->..., "SpawnJobId"->...|>`

### ClaudeOrchestrationResult[orchJobId] → Association | Missing
完了済みジョブの最終結果 (ClaudeRunOrchestration と同形)。未完了なら Missing。

### ClaudeOrchestrationWait[orchJobId, timeoutSec] → Association
完了まで待機 (テスト/スクリプト専用、対話セルでは避ける)。timeoutSec 既定 300。

### ClaudeOrchestrationCancel[orchJobId]
実行中 DAG を中止しレジストリから除去。

### ClaudeOrchestrationJobs[] → Dataset
追跡中の orchestration ジョブ一覧。

### $ClaudeOrchestratorAsyncMode
型: True/False, 初期値: True
$ClaudeEvalHook が非同期 (ClaudeRunOrchestrationAsync) と同期 (ClaudeRunOrchestration) のどちらを使うかを制御。False で旧同期挙動。

## Final Action 分離 (spec I11 / 罠 #30)
desktop/FrontEnd 操作 (SystemOpen 等) は scheduled task では効かないため、final action を分離しユーザーのメインカーネル評価で実行する。

### ClaudeOrchestratorClassifyArtifactActions[artifacts, accessSpec] → Association
各 artifact の HeldExpr を NBValidateHeldExpr で判定し safe computation node と final action node に振り分ける。artifacts は taskId->artifact の Association または artifact の List。HeldExpr/Payload["HeldExpr"] 無しは Safe 扱い。
→ `<|"Safe"->{...}, "Final"->{...}, "Diagnostics"->{...}|>`
各 Final 要素: `<|"TaskId", "Artifact", "Validation", "ExecutionPlacement", "BlockingRisk", "EffectClass", "Decision"|>`

### ClaudeOrchestratorExtractFinalActions[orchestrationResult, accessSpec] → Association
ClaudeRunOrchestration 結果から RequiresFinalNode な action を分離。元 result に `"FinalActions"`/`"SafeArtifacts"`/`"HasFinalActions"` を加えた Association。final action は自動実行せず承認後にメインカーネル評価で実行する前提。

### ClaudeOrchestrationShowFinalActions[orchJobId] → Integer
async orchestration 完了後、分離された final action を承認ボタンセルとして notebook に提示。必ずユーザーのメインカーネル評価で呼ぶこと (scheduled task から呼ぶと SystemOpen/notebook 書込が無反応)。ボタン本体 (Method->Queued) 押下時に初めて SystemOpen 実行。→ 提示件数。

### ClaudeOrchestratorPresentFinalActions[finalActions, accessSpec, opts] → Association
分離済み final action を承認 UI 提示形に整える。
→ `<|"Mode", "Items"->{...}, "Count"|>`
Options: Mode -> "Present" (UI 用 record を返すのみ) | "Enqueue" (NBEnqueueFinalAction で queue 化し AsyncActive 解除後の実行に委ねる)

## Real LLM 統合
### ClaudeRealLLMAvailable[] → True/False
real-LLM 統合が構成済みか ($ClaudeOrchestratorRealLLMEndpoint と env CLAUDE_ORCH_REAL_LLM をチェック)。

### ClaudeRealLLMQuery[prompt] → String | $Failed
構成済み endpoint に prompt を投げ応答 String を返す。

### ClaudeRealLLMDiagnose[prompt] → Association
real LLM 呼び出しを実行し診断情報 (endpoint/CLI パス/ExitCode/raw stdout/unwrap 結果/JSON parse 可否) を返す。W1-W3 失敗の切り分け用。

### ClaudeRealLLMDiagnosePlan[input] → Association
実 LLM planner パイプラインを走らせ、plan 結果・raw LLM 応答 head・task count・status・error 情報を返す。W1 失敗切り分け用。

## Artifact deposit / handler 登録
### ClaudeOrchestratorDepositArtifacts[artifacts, opts] → Association
worker 成果物 (taskId->artifact の Association) をメインカーネル (単一書き手) から SourceVault へ append-only deposit し各 sv://artifact/.. URI を返す。SourceVault`SourceVaultMCPDeposit を弱呼び出しし、未ロードなら Status->Skipped。認可は provider 'orchestrator-worker' の AccessProfile 経由 (AllowedOperations に DepositArtifact)。
→ `<|Status, Deposits (taskId-><|Status, URI, Detail|>), URIs|>`
Options: "Provider"->"orchestrator-worker", "ModelId"->"worker", "SessionId"->Automatic, "PrivacyLevel"->Automatic, "Mode"->"commit"

### ClaudeWorkflowRegisterHandler[functionId, spec] → Association
非SourceVault callable を Orchestrator 所有の handler allowlist に登録 (SourceVault PromptRouter の SourceVaultCallableAllowlistView がこの登録を weak-call で取り込む拡張点)。同一 functionId は置換。→ 登録エントリ。
spec keys: "Symbol" (必須・評価しないシンボル), "UseAsFunctionRoute" (既定 True), "UseAsHandlerRef" (既定 True), "SideEffectClass" ("ReadOnly"|"SafeCreate"|.. 既定 "ReadOnly"), "OwnerPackage" (String)

### ClaudeWorkflowHandlerAllowlist[] → Association
登録済み handler allowlist (FunctionId -> エントリ)。空なら `<||>`。

### $ClaudeWorkflowHandlerRegistry
型: Association (FunctionId -> エントリ)
登録済み handler。Get 再ロードでも保持 (未設定時のみ初期化)。

## Directives 統合 (ClaudeOrchestrator` 名前空間)
worker prompt 前置 (= LLM に何を読ませるか) を扱う。[claudecode_directives](https://github.com/transreal/claudecode_directives) 連携。未ロード/repository 未読込なら passthrough。`$ClaudeOrchestratorEnableDirectives` (既定 True、BeginPackage 前設定) で統合自体を無効化可能。

### ClaudeOrchestrator`DirectivesEnabledQ[] → True/False
ClaudeDirectives がロードされ repository も読込済みなら True。False なら hook は passthrough。

### ClaudeOrchestrator`DirectivesPreviewPrefix[role, model, goal] → String
hook を介さず directive prefix 文字列を直接取得 (デバッグ用)。

### ClaudeOrchestrator`DirectivesSelected[role, model, goal] → Association
bundle の DirectiveMeta から選択結果を返す。→ `<|"Rules"->{...}, "Skills"->{...}, "Mode"->modeStr, "Tokens"->n, "Model"->resolvedModelStr|>`

### ClaudeOrchestrator`DirectivesResolveBundle[taskSpec, opts] → bundle
TaskSpec の Role/Goal/Inputs/DependsOn から ClaudeDirectives bundle を解決。
Options: "Model" -> spec, "Mode" -> Automatic|"Full"|"Summary"|"Index"|"Lazy", "TokenBudget" -> Integer|Automatic, "MaxSkills" -> Integer

### ClaudeOrchestrator`DirectivesNormalizeModel[modelSpec, role] → String
directive projection 用のモデル名文字列を返す。String / List ({provider,model,url}) / Automatic / None を処理。

### ClaudeOrchestrator`DirectivesInvalidateCache[]
キャッシュ済み ClaudeDirectives repository を破棄し次回ディスク再読込。

### ClaudeOrchestrator`DirectivesAutoLoadStatus[] → String
直近の repository auto-load 試行結果の説明文字列。EnabledQ[] が False の診断用。

### ClaudeOrchestrator`DirectivesForceLoad[] / [path]
repository 読込を再試行 (path 指定可)。auto-load フラグをリセットし EnabledQ[] を再試行させる。

### ClaudeOrchestrator`$DirectivesVerbose
型: True/False, 初期値: False
True で directive prefix 構築のたびに診断出力。

## Routing 統合 (ClaudeOrchestrator` 名前空間)
queryFn 振り分け (= どの LLM が走るか) を扱う。CLI = ClaudeQueryBg / API = iQueryViaAPI。Model spec: String "claude-*" -> CLI (Model オプションは渡さず常に CLI 既定モデル)、ローカル名 "qwen.."/"llama.."/"mistral.."/"phi-.."/"deepseek.."/"gemma.."/"muse-glimmer.." -> $ClaudePrivateModel に展開して API、List {prov,model,url} -> API、Automatic+role -> role 別 default ($ClaudeRoleDefaultModels、既定 "claude-opus-4.7")。role 別 default の値 {provider, model} は、ローカル以外の provider なら CLI、ローカル (lmstudio / freetoken / llamacpp) なら API になる。ローカルの送り先は、{provider, model, url} と URL まで書いてあればそれ、無ければ起動時の $ClaudeModel がローカルならそのモデル、そうでなければ $ClaudePrivateModel。どちらも無ければ CLI (ConfidentialDraft だけは CLI に落とさず、$ClaudeModel も見ない)。明示的な queryFn (Symbol/Function) は常に passthrough。API/CLI いずれも使えない場合は空文字列を返す queryFn にフォールバック。API 経路の queryFn は送信前に claudecode の ClaudeLocalLLMAccessCheck (PL 1.0 とみなす) で LAN 上のローカル LLM へ送ってよいかを確かめ、止められたら "Error: ..." 文字列を返す。`$ClaudeOrchestratorEnableRouting` (既定 True) で統合自体を無効化可能。

### ClaudeOrchestrator`RoutingEnabledQ[] → True/False
CLI または API の少なくとも一方が呼び出し可能なら True。

### ClaudeOrchestrator`RoutingPreviewModel[role, model] → spec
role-aware default lookup と qwen->$ClaudePrivateModel 展開後の解決済み model spec。引数省略時 role:"", model:Automatic。

### ClaudeOrchestrator`RoutingGetInfo[role, model] → Association
→ `<|"Source"->str, "Path"->"CLI"|"API"|"Explicit"|"Empty", "Model"->resolved, "Role"->role, "QueryFunction"->fn|>`。引数省略時 role:"", model:Automatic。

### ClaudeOrchestrator`RoutingListPaths[] → Association
利用可能な routing path。→ `<|"CLI"->bool, "API"->bool, "PrivateModel"->bool, "RoleDefaults"->bool|>`

### ClaudeOrchestrator`$RoutingVerbose
型: True/False, 初期値: False
True で ResolveQueryFnForRole 呼出のたびに診断出力。

## A4 hook (ClaudeOrchestrator` 名前空間)
Directives/Routing が本格実装で再定義する低レベル hook。`$ClaudeOrchestratorEnableA4Stub` (既定 True) でロードを制御 (本格実装が無効化されている場合の passthrough stub)。stub は既存 DownValues があれば上書きしない (再ロード安全)。worker プロンプト組立て時の A4InjectDirectivePrefix / A5InjectSourceVaultContext と ParseProposal 後の A6PostProcessParseProposal は、そのシンボルに DownValues があるときだけ適用される (2026-11-06 修正: 判定が常に True になり、そのとき出るメッセージで非同期 worker が毎回同期版に落ちていた)。

### ClaudeOrchestrator`A4InjectDirectivePrefix[prompt, role, model, goal] → String
prompt に directive prefix を前置 (Directives 未ロード時 passthrough)。

### ClaudeOrchestrator`A4ResolveQueryFnForRole[queryFn, model, role] → Association
queryFn が明示なら respect、Automatic なら role/model から CLI/API closure を構築。→ `<|"QueryFunction"->fn, "Source"->str, "Path"->..., "Model"->resolved, "Role"->role|>`

### ClaudeOrchestrator`A4ResolveModelForRole[role, model] → spec
role に応じた model 解決 (iResolveModelInternal)。

## CommitSafety 統合
LLM-backed commit と iDeterministicSlideCommit がいずれも失敗/不十分時の 3rd-tier fallback。payload を Markdown 解析して Cell list を生成し target notebook へ書込む (Title->Section, Summary/Description/Body等のテキスト系キー->Markdown解析, Code/Source等のコード系キー->Input, KeyPoints/Bullets等のリスト系キー->Subsection+ItemParagraph, heading (#/##/###)->Section/Subsection, bullet (-/*)->ItemParagraph, ``` コードブロック->Input)。ClaudeOrchestrator.wl の Private context に直接定義され独立した BeginPackage は持たない。`$ClaudeOrchestratorEnableCommitSafety` (既定 True) で無効化可能; 無効時はこの fallback 自体がロードされない。

### ClaudeOrchestrator`$ClaudeCommitSafetyVersion
型: String。commit safety パッチのバージョン文字列。

## 変数・定数
### $ClaudeOrchestratorVersion
型: String — パッケージバージョン。

### $ClaudeOrchestratorRoles
型: List — 許容 Role: `{"Explore", "Plan", "Draft", "Verify", "Reduce", "Commit"}`

### $ClaudeOrchestratorCapabilities
型: Association — Role -> Capability リスト。

### $ClaudeOrchestratorDenyHeads
型: List — worker が提案禁止の head (NotebookWrite, CreateNotebook, EvaluationNotebook, RunProcess, SystemCredential 等)。

### $ClaudeOrchestratorRealLLMEndpoint
型: None | "ClaudeCode" | "CLI" | fn[prompt], 初期値: None
real LLM 統合先。None で統合テストスキップ、"ClaudeCode" で ClaudeCode`ClaudeQueryBg (同期版)、"CLI" で claude CLI を RunProcess 呼出、fn[prompt] でカスタム関数。env CLAUDE_ORCH_REAL_LLM でも opt-in 可。

### $ClaudeOrchestratorCLICommand
型: Automatic | String, 初期値: Automatic
CLI mode の実行ファイル名/フルパス。Automatic は OS 依存 ("claude"/Unix, "claude.cmd"/Windows)。env CLAUDE_ORCH_CLI_PATH で上書き可。

### $ClaudeEvalAutoSkipKeywords
型: List (String)
Auto モードで短い factual query を Single パスにフォールバックさせるためのテクニカルマーカーリスト (パッケージ名・関数名・拡張子等)。トークンを含み、かつタスクが 300 文字未満・複雑指標なしなら Orchestrator を通らず Single パスで処理。ユーザ拡張可。

### $ClaudeEvalAutoFactualEndings
型: List (String)
Auto モードで Single フォールバックさせる「調査・質問型」の語尾・フレーズ ("を調べて"「を教えて」check if compare 等)。

### $ClaudeEvalAutoComplexMarkers
型: List (String)
Orchestrator 経路を通すべき複雑タスクを識別するマーカー (スライド・レポート・プレゼン・複数成果物要求など)。

### ClaudeOrchestrator`$DirectivesVersion / $RoutingVersion / $A4StubVersion / $ClaudeCommitSafetyVersion / $ClaudePromptWorkflowVersion
型: String — 各統合サブモジュールのバージョン文字列。

### 機能オン/オフフラグ (BeginPackage 前に設定で効果)
型: True/False, 初期値: いずれも True
`$ClaudeOrchestratorEnableDirectives`, `$ClaudeOrchestratorEnableRouting`, `$ClaudeOrchestratorEnableCommitSafety`, `$ClaudeOrchestratorEnableA4Stub` — 対応する統合サブモジュールの読込を制御 (未定義なら True に初期化)。
`Global`$ClaudeOrchestratorDisablePromptWorkflowAutoLoad = True` でロード前に設定すると promptworkflow 自動ロードを抑止。
`Global`$ClaudeOrchestratorEnableStateGraphCompat = True` でロード前に設定すると deprecated な ClaudeOrchestrator_stategraph.wl (ClaudeStateGraph` 互換層) を自動ロードする (既定は不読込。実ロジックは ClaudeOrchestrator`Workflow` に吸収済みで、実利用箇所が無いことを確認した上で既定オフにされている)。