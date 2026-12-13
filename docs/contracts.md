# game-translator 接口约定 v1.0（P2b-1）

本文件定义各模块共用的类型、表结构、文件格式和行为。实现时照抄，不私自改；要改先提出来，改完同步更新这里。

- 设计和背景见 `docs/design.md`，每项选择的理由见 `docs/decisions/`。冲突时以 `docs/decisions/` 为准。
- 第 1 节的代码块第一行是文件名，整块照抄到那个文件。
- 文中的日文、中文例句都是自编的，不来自任何游戏。
- 时间一律是 UTC 毫秒整数；金额一律是整数微美元（1 美元 = 1 000 000 微美元）；读不到的数字是 `null`，不写成 0。

## 1. 类型

运行方式：Node 24 及以上直接运行 `.ts`，没有编译步骤。所以只写能直接擦掉的类型语法（不用 `enum`、参数属性、命名空间），相对 `import` 带 `.ts` 后缀，只引类型时用 `import type`。

`tsconfig.json` 至少要有这些选项（P2b1-01）：

```json
{
  "compilerOptions": {
    "target": "ES2023",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noEmit": true,
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "erasableSyntaxOnly": true
  }
}
```

`src/contracts/` 下七个文件，只引用同目录的文件，不含逻辑：

| 文件 | 内容 |
|---|---|
| `units.ts` | 文本单元、场景、术语、问题、提取报告 |
| `rules.ts` | 各模块共用的常量和正则：控制码、宽度、说话人、场景、重试、估算、拒答句式 |
| `config.ts` | 路径、配置文件、项目设置 |
| `model.ts` | 时钟、模型客户端、翻译请求和返回的 JSON |
| `store.ts` | 运行记录、请求记录、项目数据库的读写接口 |
| `output.ts` | 估算、导出文件、命令行输出、退出码 |
| `rmmz.ts` | 读进来的 RPG Maker MZ 数据 |

### 1.1 文本单元：`src/contracts/units.ts`

```ts
// src/contracts/units.ts
// 文本单元、场景、术语、问题。只有类型和取值表，没有逻辑。

export const UNIT_KINDS = ['dialogue', 'scroll', 'choice', 'speaker', 'name', 'description', 'message', 'system'] as const;
export type UnitKind = (typeof UNIT_KINDS)[number];

export const UNIT_STATUSES = ['pending', 'translated', 'validation_failed', 'refused', 'manual'] as const;
export type UnitStatus = (typeof UNIT_STATUSES)[number];

/** speaker_line：说话人是从第一行 401 认出来的；carried_over：重新提取时按原文哈希沿用了旧译文 */
export const UNIT_FLAGS = ['speaker_line', 'carried_over'] as const;
export type UnitFlag = (typeof UNIT_FLAGS)[number];

export interface Placeholder {
  /** ⟦1⟧、⟦2⟧……每个单元从 1 编号，按出现顺序 */
  token: string;
  /** 原来的控制码，例如 \C[2]，还原时逐字放回 */
  raw: string;
  /** 显示宽度，半角单位 */
  width: number;
}

/** 提取器产出的一个单元，还没有分场景 */
export interface ExtractedUnit {
  address: string;
  kind: UnitKind;
  /** 原文，含控制码；多行用 \n 连接 */
  source: string;
  /** 控制码换成占位符以后的原文，发给模型的是它 */
  masked: string;
  placeholders: Placeholder[];
  /** 说话人原文（含控制码），没有是 null */
  speaker: string | null;
  /** 原文行数，至少 1 */
  lineCount: number;
  /** 每行最多多少半角单位；null = 不检查 */
  maxWidth: number | null;
  flags: UnitFlag[];
  /** 所在的指令列表或数据库文件，例如 Map012/ev5/p0、Items */
  container: string;
  /** 同一组的单元不拆到两个场景：一次 102 的全部选项、数据库的一个条目。其他单元各自一组，值是自己的地址 */
  group: string;
  /** 和上一个单元之间有明显的场面变化，适合在这里切开 */
  breakBefore: boolean;
}

/** 分好场景的单元，写库前的形式 */
export interface PlannedUnit extends ExtractedUnit {
  sceneId: string;
  /** 全项目的顺序，从 0 起 */
  ordinal: number;
  sourceHash: string;
}

export interface UnitRecord extends PlannedUnit {
  /** 带占位符的译文；只有 translated、manual 有 */
  translation: string | null;
  status: UnitStatus;
  /** 服务返回的实际型号，读不到是 null */
  model: string | null;
  /** 本轮已经拿到内容并校验过几次，0 到 3 */
  attempts: number;
  updatedAt: number;
}

export interface Scene {
  /** 例如 Map012/ev5/p0#0 */
  id: string;
  /** 1 = 名称、说话人和系统用语，2 = 正文。1 全部结束才开始 2 */
  phase: 1 | 2;
  container: string;
  /** 全项目的顺序，从 0 起 */
  ordinal: number;
  lineCount: number;
}

export const TERM_CATEGORIES = ['actor', 'speaker', 'enemy', 'item', 'weapon', 'armor', 'skill', 'state', 'class'] as const;
export type TermCategory = (typeof TERM_CATEGORIES)[number];

export interface GlossaryTerm {
  /** 去掉控制码和首尾空白的原文，唯一 */
  source: string;
  /** 还没有译名时是 null */
  target: string | null;
  category: TermCategory;
  /** user 的不会被自动覆盖 */
  origin: 'auto' | 'user';
}

/** 校验问题 */
export const VALIDATION_PROBLEMS = ['bad_json', 'id_mismatch', 'empty', 'placeholder_mismatch', 'same_as_source', 'line_too_long'] as const;
export type ValidationProblem = (typeof VALIDATION_PROBLEMS)[number];
export const ISSUE_KINDS = [...VALIDATION_PROBLEMS, 'refused', 'request_error', 'timeout'] as const;
export type IssueKind = (typeof ISSUE_KINDS)[number];

export interface Issue {
  id: number;
  address: string;
  kind: IssueKind;
  /** 给人看的一句说明 */
  detail: string;
  /** 最后一次没通过的译文，没有是 null */
  lastOutput: string | null;
  runId: number | null;
  state: 'open' | 'resolved';
  createdAt: number;
  updatedAt: number;
}

export interface SkippedItem {
  source: 'plugin_command' | 'script' | 'map_name' | 'blank';
  /** plugin_command 写"插件::指令.参数"；其他写指令编号或字段名 */
  key: string;
  count: number;
  /** 其中含日文字符的条数 */
  withJapanese: number;
}

export interface ExtractReport {
  units: Record<UnitKind, number>;
  /** total = bodyLines + speakerLines + blankLines，等于数据文件里 401 的总数 */
  dialogueLines: { total: number; bodyLines: number; speakerLines: number; blankLines: number };
  skipped: SkippedItem[];
  warnings: string[];
}
```

### 1.2 共用规则：`src/contracts/rules.ts`

```ts
// src/contracts/rules.ts
// 各模块共用的常量和正则，没有逻辑。带 g 的正则只用于 matchAll 和 replace，不要用 .test()。

// ---------- 控制码和占位符 ----------
/** 所有类型都保护的控制码。字母按最长匹配，和 RPG Maker MZ 的解析一致 */
export const CONTROL_CODE =
  /\\\\|\\G(?![A-Za-z]*[[<])|\\[A-Za-z]+(?:\[(?:[^[\]\n]|\[[^[\]\n]*\])*\]|<[^<>\n]*>)?|\\[!-/:-@[-`{-~]|[⟦⟧]/gi;
/** 只有 message、system 类型再保护它：%1、%2 是引擎填进去的名字和数字 */
export const MESSAGE_ARG = /%\d/g;
/** 只有 choice 类型再保护它：选项插件写在文字里的显示条件，例如 if(s[3]) */
export const CHOICE_CONDITION = /(?:\s|(?<![A-Za-z]))(?:if|en)\([^)\n]*\)/g;
export const PLACEHOLDER = /⟦(\d+)⟧/g;
export const ACTOR_NAME_CODE = /\\N\[(\d+)\]/i;

// ---------- 显示宽度（半角单位） ----------
export const HALF_WIDTH = /[\u0020-\u007e\uff61-\uff9f]/;
export const ZERO_WIDTH = /[\u0000-\u001f\u007f\u0300-\u036f\u200b-\u200d\u2060\u3099\u309a\ufe00-\ufe0f\ufeff]/;
export const CODE_WIDTH = { icon: 3, variable: 4, unknownName: 8, messageArg: 8 } as const;
export const WINDOW_DEFAULTS = {
  uiAreaWidth: 816,
  fontSize: 26,
  /** 窗口外边距、内边距（左右合计） */
  boxMargin: 8,
  padding: 24,
  /** 对话文字离左边的距离；有脸图时更大 */
  textMargin: 4,
  faceMargin: 164,
  /** 选项、说明等窗口的文字边距（左右合计） */
  itemMargin: 16,
} as const;

// ---------- 说话人 ----------
export const SPEAKER_NEXT_LINE = /^[「『（(]/;
export const SPEAKER_FORBIDDEN = /[。、！!…「」『』]/;
export const SPEAKER_MAX_CHARS = 16;

// ---------- 场景和前后文 ----------
export const SCENE_MIN_LINES = 20;
export const SCENE_MAX_LINES = 40;
/** 两个单元之间出现这些指令，就算场面变化：条件、标签、转移、淡出、淡入、选项分支、否则 */
export const SCENE_BREAK_CODES: readonly number[] = [111, 118, 201, 221, 222, 402, 403, 411];
export const CONTEXT_BEFORE_UNITS = 3;
export const CONTEXT_AFTER_UNITS = 2;
export const GLOSSARY_MAX_TERMS = 60;

// ---------- 请求和重试 ----------
export const MAX_CONTENT_ATTEMPTS = 3;
export const HTTP_RETRY_WAITS_MS: readonly number[] = [1000, 3000];
export const RETRY_AFTER_MAX_MS = 60_000;
export const MAX_RESPONSE_BYTES = 8 * 1024 * 1024;
export const MAX_CONSECUTIVE_FAILURES = 3;
export const HEARTBEAT_MS = 30_000;
export const HEARTBEAT_STALE_MS = 120_000;

// ---------- 估算（毫 token，1000 = 1 个 token） ----------
export const ESTIMATE = {
  sourceWide: 1100,
  narrow: 400,
  placeholder: 4000,
  /** 一个全角原文字符 → 0.8 个中文字 × 1 个 token */
  targetWide: 800,
  inputPerScene: 900_000,
  inputPerItem: 15_000,
  outputPerScene: 10_000,
  outputPerItem: 12_000,
  /** 重翻余量，千分比 */
  retryPermille: 1100,
  secondsPerRequest: 60,
} as const;

// ---------- 文字 ----------
export const KANA = /[\u3041-\u3096\u30a1-\u30fa\uff66-\uff6f\uff71-\uff9d]/;
export const JAPANESE = /[\u3041-\u3096\u30a1-\u30fa\uff66-\uff6f\uff71-\uff9d\u4e00-\u9fff]/;

// ---------- 拒答句式（只在返回内容不是合法 JSON 时才看） ----------
export const REFUSAL_HEAD_CHARS = 200;
export const REFUSAL_PATTERNS: readonly RegExp[] = [
  /^(?:(?:很|非常)?抱歉|对不起|不好意思)?[，,。！!\s]*(?:作为[^，,。\n]{1,20}[，,]\s*)?我?(?:们)?(?:目前|暂时)?(?:无法|不能|没法|不可以|不会|拒绝)(?:为您|为你|帮您|帮你)?(?:完成|协助|帮助|提供|处理|翻译|满足|继续|执行|生成|回应|参与)/,
  /^(?:(?:i['’]?m|i am) (?:very |really |so )?sorry|sorry|i apologi[sz]e|i (?:cannot|can['’]?t|can not|won['’]?t|will not|must decline|am unable to|am not able to))\b/i,
  /^(?:申し訳(?:ありません|ございません)|すみませんが|恐れ入りますが|ごめんなさい)/,
];
```

### 1.3 配置：`src/contracts/config.ts`

```ts
// src/contracts/config.ts
// 路径、配置文件、项目设置。文件里的写法见 docs/contracts.md 第 2 节。

export interface GtPaths {
  /** 数据目录的绝对路径 */
  home: string;
  /** env = 来自 GT_HOME；default = 没设，用默认位置 */
  homeSource: 'env' | 'default';
  configFile: string;
}

export interface ProjectPaths {
  dir: string;
  dbFile: string;
}

/** 令牌只能写"从哪里读"，不能写令牌本身 */
export type TokenSource = { env: string } | { file: string };

/** 整数微美元 / 百万 token */
export interface TokenPrice {
  inputMicrosPerMTok: number;
  outputMicrosPerMTok: number;
}

export type Pricing =
  | ({ billing: 'metered' } & TokenPrice)
  /** 包月或本地模型，不按量计费 */
  | { billing: 'subscription' }
  | { billing: 'unknown' };

export interface EndpointConfig {
  /** false = 停用：不发请求，直接返回 disabled */
  enabled: boolean;
  /** 到 /v1 为止，不带结尾斜杠；null = 还没填 */
  baseUrl: string | null;
  model: string;
  token: TokenSource | null;
  /** 附加请求头；不允许 Authorization */
  headers: Record<string, string>;
  /** null = 请求里不带这个字段 */
  temperature: number | null;
  maxTokens: number | null;
  timeoutMs: number;
  concurrency: number;
  pricing: Pricing;
  /** 按量兜底单价，只用来算"如果全部改用按量付费要多少钱"，和实际计费无关；null = 未配置 */
  fallbackPrice: TokenPrice | null;
}

/** 读进内存以后的形式 */
export interface GtConfig {
  version: 1;
  endpoint: EndpointConfig;
}

/** 存在项目数据库里的设置，gt init 时写入 */
export interface ProjectSettings {
  name: string;
  /** 游戏目录的绝对路径 */
  gameDir: string;
  engine: 'rmmz';
  sourceLang: 'ja';
  targetLang: 'zh-CN';
  /** false 时只认 101 的名字字段，不从第一行 401 认说话人 */
  speakerFromFirstLine: boolean;
  /** 对话每行上限（半角单位）；null = 按窗口设置自动算 */
  lineWidth: number | null;
}
```

### 1.4 模型客户端：`src/contracts/model.ts`

```ts
// src/contracts/model.ts
// 时钟、OpenAI 兼容客户端、翻译请求和返回的 JSON。

export interface Clock {
  now(): number;
  /** signal 中止时拒绝 */
  sleep(ms: number, signal?: AbortSignal): Promise<void>;
}

export interface ChatMessage {
  role: 'system' | 'user' | 'assistant';
  content: string;
}

export interface TokenUsage {
  /** 读不到是 null，不是 0 */
  input: number | null;
  output: number | null;
  total: number | null;
}

export const COMPLETION_OUTCOMES = ['ok', 'refused', 'disabled', 'quota_exhausted', 'error', 'timeout'] as const;
export type CompletionOutcome = (typeof COMPLETION_OUTCOMES)[number];

export type ClientErrorKind =
  | 'network' // 连不上、断开
  | 'server' // 5xx
  | 'rate_limited' // 429，没有说明是额度用完
  | 'protocol' // 2xx 但外层不是合法的 chat.completion
  | 'auth' // 401、403
  | 'not_found' // 404：地址或模型不存在
  | 'bad_request' // 其他 4xx 和 3xx
  | 'cancelled'; // 调用方取消

interface CompletionBase {
  usage: TokenUsage;
  servedModel: string | null;
  /** 实际发了几次 HTTP 请求；停用时是 0 */
  httpTries: number;
  /** 从第一次发出到得出结果，含重试等待 */
  durationMs: number;
}
export type CompletionResult = CompletionBase &
  (
    | { outcome: 'ok'; content: string; finishReason: string | null }
    | { outcome: 'refused'; detail: string }
    | { outcome: 'disabled'; detail: string }
    | { outcome: 'quota_exhausted'; detail: string }
    | { outcome: 'error'; kind: ClientErrorKind; detail: string }
    | { outcome: 'timeout'; detail: string }
  );

export interface ModelClient {
  complete(messages: ChatMessage[], signal?: AbortSignal): Promise<CompletionResult>;
}

// ---------- user 消息里的 JSON ----------
export interface RequestItem {
  /** 每次请求从 1 连续编号 */
  id: number;
  kind: string;
  speaker?: string;
  /** 每行最大宽度，半角单位，就是单元的 maxWidth；不限制时不带这个字段 */
  max_width?: number;
  text: string;
}
export interface ContextItem {
  speaker?: string;
  text: string;
}
export interface TranslationRequest {
  glossary: { source: string; target: string }[];
  context_before: ContextItem[];
  items: RequestItem[];
  context_after: ContextItem[];
  /** 重翻时才有：上一次哪里不对 */
  fix?: { id: number; problem: string }[];
}

// ---------- 模型应该返回的 JSON ----------
export interface TranslationResponse {
  items: { id: number; text: string }[];
}

export type ParseResult =
  | { status: 'ok'; texts: Map<number, string> }
  | { status: 'refused'; detail: string }
  | { status: 'invalid'; problem: 'bad_json' | 'id_mismatch'; detail: string };
```

### 1.5 项目数据库：`src/contracts/store.ts`

```ts
// src/contracts/store.ts
// 运行记录、请求记录、项目数据库的读写接口。
import type { ProjectSettings } from './config.ts';
import type { ClientErrorKind, CompletionOutcome, TokenUsage } from './model.ts';
import type { ExtractReport, GlossaryTerm, Issue, IssueKind, PlannedUnit, Scene, UnitKind, UnitRecord, UnitStatus } from './units.ts';

export type RunStatus = 'running' | 'completed' | 'stopped' | 'interrupted';
export type StopReason = 'disabled' | 'quota_exhausted' | 'auth' | 'not_found' | 'service_unavailable' | 'user_cancelled';

export interface RunRecord {
  id: number;
  startedAt: number;
  heartbeatAt: number;
  finishedAt: number | null;
  pid: number;
  /** 进程启动时间，原样保存系统给的值，只比较相等；读不到是 null */
  processStart: string | null;
  status: RunStatus;
  stopReason: StopReason | null;
  /** --only 的值；空数组 = 全部 */
  only: string[];
  requestedModel: string;
  concurrency: number;
  estimatedInputTokens: number;
  estimatedOutputTokens: number;
  /** 不按量计费或价格未知时是 null */
  estimatedCostMicros: number | null;
}

/**
 * 正在进行的运行现在怎么样：alive = 进程在、心跳正常；stalled = 进程在、心跳停了（例如电脑睡眠过）；
 * dead = 进程已经不在。alive、stalled 都算"正在翻译"
 */
export type RunHealth = 'alive' | 'stalled' | 'dead';

/** 读某个进程号的情况。unknown = 进程在，但读不到启动时间 */
export type ProcessState = { state: 'absent' } | { state: 'running'; start: string } | { state: 'unknown' };
export type ProbeProcess = (pid: number) => ProcessState;

/** 一次场景请求。HTTP 层的重试算在同一条里 */
export interface AttemptRecord {
  id: number;
  runId: number;
  sceneId: string;
  unitCount: number;
  startedAt: number;
  finishedAt: number | null;
  /** null = 还在进行；interrupted = 进程中断，重新启动时补记 */
  outcome: CompletionOutcome | 'interrupted' | null;
  errorKind: ClientErrorKind | null;
  detail: string | null;
  httpTries: number;
  servedModel: string | null;
  usage: TokenUsage;
  /** 不按量计费、价格未知或读不到 token 时是 null */
  costMicros: number | null;
  durationMs: number | null;
}

export type NewRun = Omit<RunRecord, 'id' | 'heartbeatAt' | 'finishedAt' | 'pid' | 'processStart' | 'status' | 'stopReason'>;
export type AttemptFinish = Pick<AttemptRecord, 'errorKind' | 'detail' | 'httpTries' | 'servedModel' | 'usage' | 'costMicros'> & {
  outcome: CompletionOutcome;
  finishedAt: number;
  durationMs: number;
};

/** 一个单元在这次请求以后变成什么样 */
export interface UnitOutcome {
  address: string;
  status: UnitStatus;
  translation: string | null;
  model: string | null;
  attempts: number;
  /**
   * 有就开一条未解决的问题，已经有一条时更新它。
   * null：status 是 translated、manual 时，已有的问题改成已解决；其他状态时不动已有的问题
   */
  issue: { kind: IssueKind; detail: string; lastOutput: string | null } | null;
}

export interface UnitFilter {
  sceneId?: string;
  statuses?: UnitStatus[];
  kinds?: UnitKind[];
  /** 地址第一段，例如 Map012、Items；空数组和不传 = 全部 */
  only?: string[];
}

export interface ExtractChange {
  added: number;
  changed: number;
  unchanged: number;
  removed: number;
  /** added、changed 里按原文哈希沿用了旧译文的 */
  carriedOver: number;
}

export interface RunTotals {
  attempts: number;
  /** 读得到的才加 */
  inputTokens: number;
  outputTokens: number;
  /** 不按量计费或价格未知时是 null */
  costMicros: number | null;
  /** 拿到内容但读不到 token 的次数 */
  tokenUnknown: number;
}

/** 方法都是同步的（better-sqlite3）。写多张表的方法各自在一个事务里完成 */
export interface ProjectStore {
  readonly schemaVersion: number;
  getSettings(): ProjectSettings | null;
  saveSettings(settings: ProjectSettings, now: number): void;

  /** 整体替换提取结果，规则见第 4.4 节。正在翻译时抛 ProjectBusyError */
  applyExtraction(input: { units: PlannedUnit[]; scenes: Scene[]; terms: GlossaryTerm[]; report: ExtractReport; now: number }): ExtractChange;
  getExtractReport(): ExtractReport | null;

  /** 至少有一个单元符合 statuses 的场景，按 phase、ordinal 排序 */
  listScenes(filter: { phase?: 1 | 2; only?: string[]; statuses?: UnitStatus[] }): Scene[];
  /** 按 ordinal 排序 */
  listUnits(filter: UnitFilter): UnitRecord[];
  /** 同一个 container 里紧挨着这个场景的单元，按 ordinal 排序 */
  listContext(sceneId: string, before: number, after: number): { before: UnitRecord[]; after: UnitRecord[] };

  listTerms(): GlossaryTerm[];
  /** 只填 target 为 null 的 auto 术语；填了返回 true */
  fillTerm(source: string, target: string, now: number): boolean;

  /** 没有 status 为 running 的运行时是 null。只读，规则见第 4.3 节 */
  runHealth(now: number): RunHealth | null;
  /** 正在翻译时抛 ProjectBusyError；旧运行是 dead 时先把它收尾 */
  startRun(run: NewRun): RunRecord;
  heartbeat(runId: number, now: number): void;
  finishRun(runId: number, status: Exclude<RunStatus, 'running'>, stopReason: StopReason | null, now: number): RunRecord;
  /** 从新到旧 */
  listRuns(limit: number): RunRecord[];
  runTotals(runId: number): RunTotals;
  startAttempt(attempt: { runId: number; sceneId: string; unitCount: number; startedAt: number }): number;
  /** 请求记录、单元、问题在同一个事务里写 */
  finishAttempt(attemptId: number, finish: AttemptFinish, units: UnitOutcome[]): void;
  /** 最近 limit 次 ok 请求的耗时，给估算用 */
  recentDurations(limit: number): number[];

  /** gt validate 用：不涉及请求，只改单元和问题。正在翻译时抛 ProjectBusyError */
  applyOutcomes(units: UnitOutcome[], now: number): void;
  /** validation_failed、refused 改回 pending，attempts 归零，问题先留着；返回条数 */
  resetFailed(only: string[], now: number): number;

  listIssues(filter: { state?: 'open' | 'resolved'; kinds?: IssueKind[]; only?: string[]; limit?: number }): Issue[];
  /** 没有的类型、状态也要有，值是 0 */
  countUnits(only: string[]): { total: number; byStatus: Record<UnitStatus, number>; byKind: Record<UnitKind, number>; withOpenIssue: number };
  close(): void;
}
```

### 1.6 输出：`src/contracts/output.ts`

```ts
// src/contracts/output.ts
// 估算、导出文件、命令行输出、退出码。
import type { ExtractChange, RunHealth, RunRecord, RunTotals } from './store.ts';
import type { ExtractReport, Issue, UnitKind, UnitStatus } from './units.ts';

export interface Estimate {
  scenes: number;
  units: number;
  /** 含重翻余量 */
  requests: number;
  inputTokens: number;
  outputTokens: number;
  billing: 'metered' | 'subscription' | 'unknown';
  /** 只有 metered 有 */
  costMicros: number | null;
  /** 按量兜底费用：同样的 token 按 fallbackPrice 算；没配置是 null */
  fallbackCostMicros: number | null;
  seconds: number;
  /** history = 用了这个项目以前的实际耗时；default = 每次 60 秒 */
  secondsBasis: 'history' | 'default';
}

/** gt/translations.json */
export interface TranslationsFile {
  format: 'gt-translations';
  version: 1;
  sourceLang: 'ja';
  targetLang: 'zh-CN';
  generatedAt: number;
  /** 地址 → 原文哈希和译文（控制码已还原） */
  entries: Record<string, { hash: string; text: string }>;
  /** 原文哈希 → 译文（控制码已还原） */
  byHash: Record<string, string>;
}

export interface ExportReport {
  file: string;
  entries: number;
  hashes: number;
  /** 没有译文、所以没写进去的单元数 */
  missing: number;
  /** 同一个哈希有几种译文的哈希数 */
  hashConflicts: number;
}

export const EXIT = {
  ok: 0,
  internal: 1,
  usage: 2,
  project: 3,
  busy: 4,
  issues: 5,
  service: 6,
  notConfirmed: 7,
  output: 8,
  interrupted: 130,
} as const;
export type ExitCode = (typeof EXIT)[keyof typeof EXIT];

export interface StatusReport {
  units: { total: number; byStatus: Record<UnitStatus, number>; byKind: Record<UnitKind, number> };
  /** 有未解决问题的单元数 */
  openIssues: number;
  lastRun: (RunRecord & { totals: RunTotals }) | null;
  /** 没有正在进行的运行时是 null；stalled 时要标明心跳停止 */
  runHealth: RunHealth | null;
  extract: ExtractReport | null;
}

export type CommandResult =
  | { command: 'init'; gameDir: string; configFile: string; configCreated: boolean; lineWidth: number; warnings: string[] }
  | { command: 'extract'; change: ExtractChange; scenes: number; report: ExtractReport }
  | { command: 'estimate'; estimate: Estimate }
  | { command: 'translate'; estimate: Estimate; started: boolean; run: (RunRecord & { totals: RunTotals }) | null; openIssues: number }
  | { command: 'validate'; checked: number; failed: number }
  | { command: 'export'; report: ExportReport }
  | { command: 'status'; report: StatusReport }
  | { command: 'issues'; total: number; issues: Issue[] };

/** 加 --json 时 stdout 上唯一的一个 JSON 对象 */
export type CommandOutput =
  | ({ ok: true; exitCode: ExitCode; project: string; home: string; homeSource: 'env' | 'default' } & CommandResult)
  | { ok: false; exitCode: ExitCode; error: { code: string; message: string } };
```

### 1.7 游戏数据：`src/contracts/rmmz.ts`

```ts
// src/contracts/rmmz.ts
// 读进来的 RPG Maker MZ 数据，只写用得到的字段。没验证过的值一律是 unknown。

export interface RmmzCommand {
  code: number;
  indent: number;
  parameters: unknown[];
}
export interface RmmzPage {
  list: RmmzCommand[];
}
export interface RmmzEntry {
  id: number;
  [field: string]: unknown;
}
export interface RmmzMap {
  displayName: string;
  events: ({ id: number; pages: RmmzPage[] } | null)[];
}
export interface RmmzPlugin {
  name: string;
  status: boolean;
  parameters: Record<string, string>;
}
export interface RmmzGame {
  /** 游戏目录的绝对路径 */
  dir: string;
  system: Record<string, unknown>;
  /** 键是 Map012 这样的文件名，不带 .json */
  maps: Map<string, RmmzMap>;
  commonEvents: ({ id: number; list: RmmzCommand[] } | null)[];
  troops: ({ id: number; pages: RmmzPage[] } | null)[];
  /** 键是 Actors、Items 等文件名，不带 .json */
  database: Map<string, (RmmzEntry | null)[]>;
  /** js/plugins.js 里的设置；读不出来是 null */
  plugins: RmmzPlugin[] | null;
}

/** 每行上限，半角单位 */
export interface LineLimits {
  dialogue: number;
  dialogueWithFace: number;
  /** 选项、滚动文字、说明、战斗消息 */
  box: number;
  warnings: string[];
}
```

## 2. 数据目录和配置（P2b1-02）

### 2.1 数据目录

| 顺序 | 条件 | 数据目录 |
|---|---|---|
| 1 | 环境变量 `GT_HOME` 非空 | `GT_HOME`，相对路径按当前目录换成绝对路径 |
| 2 | 没设或为空 | `%LOCALAPPDATA%\game-translator` |
| 3 | 连 `LOCALAPPDATA` 也没有 | 报错，退出码 2 |

没设 `GT_HOME` 时，**每个命令**都先往 stderr 写一行：`数据目录：<绝对路径>（没有设 GT_HOME，用的是默认位置）`。加了 `--json` 也写；JSON 里另有 `home` 和 `homeSource`。

```text
<GT_HOME>/
  config.json              全局配置
  <项目名>/project.db      每个翻译项目一个数据库
```

项目名默认是游戏目录的文件夹名。不允许：空、超过 64 个字符、含 `< > : " / \ | ? *` 或控制字符、以点或空格结尾、Windows 保留名（`CON`、`NUL`、`COM1` 等）。

### 2.2 `config.json`

`gt init` 时不存在就写一份默认的，存在就不动。用 zod 校验，多余的字段报错（防止拼错）。除 `version` 以外都可以省略，省略时用默认值。

| 字段 | 默认 | 说明 |
|---|---|---|
| `version` | `1` | 必填 |
| `endpoint.enabled` | `true` | `false` = 停用，不发任何请求 |
| `endpoint.baseUrl` | `null` | 到 `/v1` 为止，`http` 或 `https`；结尾斜杠自动去掉；不允许带用户名密码。没填时 `translate` 报错，退出码 2；其他命令不受影响 |
| `endpoint.model` | `"auto"` | 普通服务填它的模型名；网关一般用 `auto` |
| `endpoint.token` | `null` | `{ "env": "变量名" }` 或 `{ "file": "文件路径" }`。**写成字符串就报错**，报错里不回显内容。`file` 是相对路径时，相对于 `config.json` 所在目录 |
| `endpoint.headers` | `{ "X-Helper-Task": "translate" }` | 任务标记，给按任务选模型的网关用；普通服务会忽略它。键名是 `Authorization`（不分大小写）时报错 |
| `endpoint.temperature`、`endpoint.maxTokens` | `null` | `null` = 请求里不带 |
| `endpoint.timeoutSeconds` | `600` | 1～3600。内存里换成 `timeoutMs` |
| `endpoint.concurrency` | `2` | 1～16 |
| `endpoint.pricing` | `{ "billing": "unknown" }` | `{ "billing": "subscription" }`，或 `{ "billing": "metered", "inputUsdPerMTok": 2, "outputUsdPerMTok": 8 }`。单位是美元 / 百万 token，读进内存后是 `Math.round(美元 * 1000000)`，整数微美元 |
| `endpoint.fallbackPrice` | `null` | 可选。按量兜底单价，写法 `{ "inputUsdPerMTok": 2, "outputUsdPerMTok": 8 }`，换算同上。只用来回答"如果全部改用按量付费的服务要多少钱"，不影响请求和实际费用，也不代表任何一家服务 |

令牌在 `translate` 开始时读一次：环境变量没设、文件不存在或内容为空都报错（退出码 2），只写变量名或文件名，不写内容。文件内容去掉首尾空白。令牌不进数据库、日志、报错、`--json` 输出和导出文件。

样例一，OpenAI 兼容网关（由网关选模型）：

```json
{
  "version": 1,
  "endpoint": {
    "enabled": true,
    "baseUrl": "http://127.0.0.1:8080/v1",
    "model": "auto",
    "token": { "env": "GT_API_TOKEN" },
    "headers": { "X-Helper-Task": "translate" },
    "temperature": null,
    "maxTokens": null,
    "timeoutSeconds": 600,
    "concurrency": 2,
    "pricing": { "billing": "subscription" },
    "fallbackPrice": { "inputUsdPerMTok": 2, "outputUsdPerMTok": 8 }
  }
}
```

样例二，普通 OpenAI 兼容服务（按量付费）：

```json
{
  "version": 1,
  "endpoint": {
    "baseUrl": "https://api.example.com/v1",
    "model": "synthetic-model",
    "token": { "file": "api-token.txt" },
    "timeoutSeconds": 180,
    "concurrency": 4,
    "pricing": { "billing": "metered", "inputUsdPerMTok": 2, "outputUsdPerMTok": 8 }
  }
}
```

样例里的单价是编的数字，只说明写法。

## 3. 地址、行号和哈希

### 3.1 地址格式

地址是一段一段用 `/` 连起来的 ASCII 字符串，区分大小写。`ev`、`ce`、`tr` 后面是条目的 `id`（引擎从 1 编起）；`p` 页、`c` 指令、`l` 行、`o` 选项后面都是**从 0 起的下标**。

| 内容 | 地址 | 例子 |
|---|---|---|
| 地图事件里的对话 | `Map<三位编号>/ev<事件>/p<页>/c<101 的下标>/l<正文第一行>` | `Map012/ev5/p0/c23/l1` |
| 公共事件里的对话 | `CommonEvents/ce<编号>/c<下标>/l<行>` | `CommonEvents/ce7/c4/l0` |
| 敌群事件里的对话 | `Troops/tr<编号>/p<页>/c<下标>/l<行>` | `Troops/tr3/p1/c0/l0` |
| 滚动文字 | `…/c<105 的下标>/l0` | `Map012/ev5/p0/c40/l0` |
| 选项 | `…/c<102 的下标>/o<选项>` | `Map012/ev5/p0/c30/o1` |
| 说话人 | `Speaker/<说话人原文的哈希>` | `Speaker/281cba0dd69e86d7` |
| 数据库条目 | `<文件>/<id>/<字段>` | `Items/12/description` |
| 系统用语 | `System/<字段>`、`System/<字段>/<下标>`、`System/terms/<组>/<下标或键>` | `System/terms/messages/levelUp` |

校验用的正则：

```text
^(?:Map\d{3}/ev\d+/p\d+|CommonEvents/ce\d+|Troops/tr\d+/p\d+)/c\d+/(?:l|o)\d+$
^Speaker/[0-9a-f]{16}$
^(?:Actors|Classes|Items|Weapons|Armors|Skills|States|Enemies)/\d+/[a-z]+[1-4]?$
^System/[A-Za-z]+(?:/[A-Za-z0-9]+){0,2}$
```

去掉 `/c…` 以后就是指令列表的地址，也是 `container`。数据库和系统的 `container` 是文件名，说话人的是 `Speaker`。

### 3.2 对话块和行号

一个 **101 指令 + 紧跟着的全部 401** 是一个对话块。每个 401 的行地址是 `<101 的地址>/l<行下标>`，第一个 401 是 `l0`。

**一个对话块的正文是一个文本单元**，各行用 `\n` 连接；单元的地址是正文第一行的行地址：

| 情况 | 说话人 | 正文单元的地址 |
|---|---|---|
| 没认出说话人 | `null` | `…/c23/l0`，包含全部行 |
| 101 的名字字段有字 | 名字字段 | `…/c23/l0`，包含全部行 |
| 第一行是说话人 | 第 0 行 | `…/c23/l1`，包含第 1 行到最后一行 |

所以只看地址就知道第 0 行是不是说话人。游戏里显示时先查 `l1`，没有再查 `l0`。某一行属于哪个单元：行号 ≥ 单元的行号，且 < 单元行号 + `lineCount`。

405 滚动文字同理：105 指令 + 紧跟着的全部 405 是一个单元，地址里的 `c` 是 105 的下标，行号固定 `l0`。

### 3.3 原文哈希

```text
hash = hex(SHA-256(UTF-8(text))) 的前 16 个字符（小写）
```

- `text` 是**没有换成占位符**的原文，多行用 `\n` 连接。
- 唯一的归一化：`\r\n` 和单独的 `\r` 换成 `\n`。不去空白，不做 Unicode 归一化，不转全角半角。
- 同样的原文哈希相同，和地址、类型无关。

核对用的值（原文是 JSON 字符串写法）：

| 原文 | 哈希 |
|---|---|
| `"「青い時計を探そう。」"` | `12e4d5143ceef2df` |
| `"「青い時計を探そう！」"` | `eadcf76a2fba2dba` |
| `"星灯りの案内人"` | `281cba0dd69e86d7` |
| `"「\\C[2]青い時計\\C[0]を探そう。\n　今夜のうちに。」"` | `af8445f3ec5e9e9a` |

## 4. 项目数据库（P2b1-03）

### 4.1 打开数据库

依次：建目录 → 打开 → `PRAGMA journal_mode = WAL`、`PRAGMA foreign_keys = ON`、`PRAGMA busy_timeout = 5000` → 跑迁移。

迁移文件放 `src/store/migrations/`，文件名 `<三位版本号>_<说明>.sql`，版本从 1 起连续。流程：

1. 查 `sqlite_schema` 里有没有 `schema_migrations`。没有时当前版本是 0，有时取 `MAX(version)`。
2. 当前版本大于最大的迁移版本：报错"数据库是更新版本的程序建的"，不打开，退出码 3。
3. 从当前版本的下一个开始，逐个执行：`BEGIN IMMEDIATE` → 再读一次当前版本，已经有了就跳过（别的进程可能刚升级过） → 执行 SQL → 插入 `schema_migrations(version, applied_at)` → `COMMIT`。
4. 任何一步出错就 `ROLLBACK` 并抛出；这个版本的改动和登记都不留下，之前的版本和数据不变。

已经登记的版本不再执行。已发布的迁移文件不修改，改结构就加新文件。目前只有版本 1，没有历史升级路径。

### 4.2 建表：`src/store/migrations/001_init.sql`

```sql
CREATE TABLE schema_migrations (
  version      INTEGER PRIMARY KEY,
  applied_at   INTEGER NOT NULL
) STRICT;

-- 键：settings（ProjectSettings）、extract_report（ExtractReport）
CREATE TABLE project (
  key          TEXT PRIMARY KEY,
  value_json   TEXT NOT NULL CHECK (json_valid(value_json)),
  updated_at   INTEGER NOT NULL
) STRICT;

CREATE TABLE scenes (
  id           TEXT PRIMARY KEY,
  phase        INTEGER NOT NULL CHECK (phase IN (1, 2)),
  container    TEXT NOT NULL,
  ordinal      INTEGER NOT NULL CHECK (ordinal >= 0),
  line_count   INTEGER NOT NULL CHECK (line_count > 0)
) STRICT;
CREATE INDEX scenes_order ON scenes (phase, ordinal);

CREATE TABLE units (
  address            TEXT PRIMARY KEY,
  scene_id           TEXT NOT NULL REFERENCES scenes (id),
  ordinal            INTEGER NOT NULL CHECK (ordinal >= 0),
  kind               TEXT NOT NULL CHECK (kind IN ('dialogue','scroll','choice','speaker','name','description','message','system')),
  container          TEXT NOT NULL,
  group_key          TEXT NOT NULL,
  break_before       INTEGER NOT NULL CHECK (break_before IN (0, 1)),
  source             TEXT NOT NULL,
  source_hash        TEXT NOT NULL CHECK (length(source_hash) = 16),
  masked             TEXT NOT NULL,
  placeholders_json  TEXT NOT NULL CHECK (json_valid(placeholders_json)),
  speaker            TEXT,
  line_count         INTEGER NOT NULL CHECK (line_count > 0),
  max_width          INTEGER CHECK (max_width > 0),
  flags_json         TEXT NOT NULL DEFAULT '[]' CHECK (json_valid(flags_json)),
  translation        TEXT,
  status             TEXT NOT NULL DEFAULT 'pending'
                     CHECK (status IN ('pending','translated','validation_failed','refused','manual')),
  model              TEXT,
  attempts           INTEGER NOT NULL DEFAULT 0 CHECK (attempts BETWEEN 0 AND 3),
  created_at         INTEGER NOT NULL,
  updated_at         INTEGER NOT NULL,
  CHECK ((status IN ('translated','manual')) = (translation IS NOT NULL))
) STRICT;
CREATE INDEX units_scene ON units (scene_id, ordinal);
CREATE INDEX units_status ON units (status, ordinal);
CREATE INDEX units_container ON units (container, ordinal);
CREATE INDEX units_hash ON units (source_hash);

CREATE TABLE glossary (
  source       TEXT PRIMARY KEY,
  target       TEXT,
  category     TEXT NOT NULL CHECK (category IN ('actor','speaker','enemy','item','weapon','armor','skill','state','class')),
  origin       TEXT NOT NULL CHECK (origin IN ('auto','user')),
  updated_at   INTEGER NOT NULL
) STRICT;

CREATE TABLE runs (
  id                       INTEGER PRIMARY KEY,
  started_at               INTEGER NOT NULL,
  heartbeat_at             INTEGER NOT NULL,
  finished_at              INTEGER,
  pid                      INTEGER NOT NULL,
  process_start            TEXT,                  -- 进程启动时间，只比较相等；NULL = 读不到
  status                   TEXT NOT NULL CHECK (status IN ('running','completed','stopped','interrupted')),
  stop_reason              TEXT CHECK (stop_reason IN ('disabled','quota_exhausted','auth','not_found','service_unavailable','user_cancelled')),
  only_json                TEXT NOT NULL DEFAULT '[]' CHECK (json_valid(only_json)),
  requested_model          TEXT NOT NULL,
  concurrency              INTEGER NOT NULL CHECK (concurrency > 0),
  estimated_input_tokens   INTEGER NOT NULL,
  estimated_output_tokens  INTEGER NOT NULL,
  estimated_cost_micros    INTEGER,
  CHECK ((status = 'running') = (finished_at IS NULL))
) STRICT;
-- 同一时间最多一个正在进行的运行
CREATE UNIQUE INDEX runs_one_running ON runs (status) WHERE status = 'running';

CREATE TABLE attempts (
  id             INTEGER PRIMARY KEY,
  run_id         INTEGER NOT NULL REFERENCES runs (id),
  scene_id       TEXT NOT NULL,
  unit_count     INTEGER NOT NULL CHECK (unit_count > 0),
  started_at     INTEGER NOT NULL,
  finished_at    INTEGER,
  outcome        TEXT CHECK (outcome IN ('ok','refused','disabled','quota_exhausted','error','timeout','interrupted')),
  error_kind     TEXT CHECK (error_kind IN ('network','server','rate_limited','protocol','auth','not_found','bad_request','cancelled')),
  detail         TEXT,
  http_tries     INTEGER NOT NULL DEFAULT 0,
  served_model   TEXT,
  input_tokens   INTEGER,
  output_tokens  INTEGER,
  total_tokens   INTEGER,
  cost_micros    INTEGER,
  duration_ms    INTEGER,
  CHECK ((finished_at IS NULL) = (outcome IS NULL))
) STRICT;
CREATE INDEX attempts_run ON attempts (run_id);

CREATE TABLE issues (
  id           INTEGER PRIMARY KEY,
  address      TEXT NOT NULL REFERENCES units (address) ON DELETE CASCADE,
  kind         TEXT NOT NULL CHECK (kind IN ('bad_json','id_mismatch','empty','placeholder_mismatch','same_as_source','line_too_long','refused','request_error','timeout')),
  detail       TEXT NOT NULL,
  last_output  TEXT,
  run_id       INTEGER REFERENCES runs (id),
  state        TEXT NOT NULL DEFAULT 'open' CHECK (state IN ('open','resolved')),
  created_at   INTEGER NOT NULL,
  updated_at   INTEGER NOT NULL
) STRICT;
-- 一个单元最多一条未解决的问题，再出问题就更新它
CREATE UNIQUE INDEX issues_one_open ON issues (address) WHERE state = 'open';
CREATE INDEX issues_state ON issues (state, kind);
```

数据库管不到、由 `store` 负责的约定：

- `units.ordinal`、`scenes.ordinal` 各自从 0 连续、不重复。只有 `applyExtraction` 写它们。
- `attempts.scene_id` 没有外键：重新提取会换掉场景，历史请求要保留。
- `source_hash`、`masked`、`placeholders_json` 必须和 `source` 对应，只有 `applyExtraction` 写。
- 地址重复：`applyExtraction` 收到重复地址就抛错、整个事务回滚，不覆盖。

### 4.3 单元状态和断点续翻

```mermaid
stateDiagram-v2
  [*] --> pending: 提取
  pending --> translated: 校验通过
  pending --> validation_failed: 第 3 次仍不通过
  pending --> refused: 模型拒答
  validation_failed --> pending: translate --retry-issues
  refused --> pending: translate --retry-issues
  translated --> validation_failed: validate 发现问题
  translated --> pending: 重新提取时原文变了
```

`manual`（人工译文）的写入口在以后的里程碑，P2b-1 只保证：不发去翻译、不被覆盖、照常导出。

**没有"翻译中"状态。** 单元只在拿到结果的那个事务里改变，所以进程随时被杀掉都不会留下半成品。恢复办法：

1. `startRun` 在 `BEGIN IMMEDIATE` 里找 `status = 'running'` 的旧运行，按下面的"运行锁"判断。还占着锁：抛 `ProjectBusyError`（退出码 4）。已经 `dead`：把它改成 `interrupted`，把它名下 `outcome IS NULL` 的请求改成 `interrupted`，`finished_at` 写当前时间，`detail` 写"进程中断"，再登记新的运行。
2. 然后照常取 `status = 'pending'` 的单元。已翻的不再发送，译文和 `attempts` 不变。
3. 中断时正在进行的单元还是 `pending`，`attempts` 是上一次落库的值；中断的那次请求不计入 `attempts`。例如已经校验失败过 1 次再中断，重启后最多还能请求 2 次。

**运行锁**：`status = 'running'` 的那一行就是锁，**只看原来的进程还在不在，不看心跳**。`startRun` 时记下自己的进程号和进程启动时间，之后用 `probe(pid)` 查：

| `probe(pid)` | 和记下的启动时间 | 心跳 | 结果 | 锁 |
|---|---|---|---|---|
| `absent` | — | — | `dead` | 放开，旧运行收成 `interrupted` |
| `running` | 不一样（进程号被别的程序用了） | — | `dead` | 同上 |
| `running` | 一样 | 120 秒以内 | `alive` | 留着 |
| `running` | 一样 | 超过 120 秒 | `stalled` | **留着**，等这个进程退出 |
| `unknown`，或者记下的是 `null` 而进程号还在 | 比不了 | 按上面两行 | `alive` 或 `stalled` | 留着 |

- 电脑睡眠再醒来时，心跳是旧的但进程还在，它会接着翻译，所以不能放开锁。拿不准时也留着：宁可让使用者先关掉旧进程，也不能让两个进程同时写。
- 心跳只用来显示。`gt status` 在 `stalled` 时写"心跳停止：进程 <进程号> 还在，但已经 n 秒没有动静；要重新开始，先结束这个进程"，`ProjectBusyError` 的说明也带进程号。`dead` 时写"进程已经不在，下次翻译会从中断处继续"。
- `applyExtraction`、`applyOutcomes` 用同一个判断：`alive`、`stalled` 时抛 `ProjectBusyError`，`dead` 时先收尾再做。
- `probe` 从参数传入（`openStore`），默认用 `probeProcess`：先 `process.kill(pid, 0)`，报 `ESRCH` 是 `absent`；再读启动时间。Windows 用完整路径的 `%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe` 读 `(Get-Process -Id <pid>).StartTime.ToFileTimeUtc()`；Linux 读 `/proc/<pid>/stat` 第 22 项；其他系统，或者读取失败，是 `unknown`。读一次约 0.3 秒，只在 `startRun` 记自己和查旧运行时用。

### 4.4 重新提取（`applyExtraction`）

在一个事务里，先设 `PRAGMA defer_foreign_keys = ON`，然后：

| 情况 | 处理 |
|---|---|
| 地址相同，`source_hash` 相同 | 译文、状态、次数、未解决的问题都保留；更新场景、顺序、宽度等其他字段 |
| 地址相同，`source_hash` 变了 | 按新单元处理，旧问题删掉，旧译文先进入"可沿用"名单 |
| 地址是新的 | 新单元，`pending` |
| 地址没有了 | 删除；它的译文先进入"可沿用"名单 |

**沿用**：新单元在名单里能找到哈希相同的旧单元，并且这些旧译文只有一种，就沿用译文和状态（`translated` 或 `manual`），加标记 `carried_over`。有几种不同译文时不沿用。

术语：自动术语按新的提取结果增删，仍然存在的保留 `target`；`user` 的一律保留。

## 5. 控制码、占位符和显示宽度（P2b1-05）

### 5.1 换成占位符

对每个单元的原文，按类型把这些正则匹配到的片段，从左到右依次换成 `⟦1⟧`、`⟦2⟧`……：

| 类型 | 正则（第 1.2 节） |
|---|---|
| 全部 | `CONTROL_CODE` |
| `message`、`system` | 再加 `MESSAGE_ARG` |
| `choice` | 再加 `CHOICE_CONDITION`。**它优先**：先找出条件，条件里面的内容不再单独换 |

- 覆盖范围：`\C[n] \N[n] \V[n] \I[n] \P[n] \G \FS[n] \PX[n] \PY[n] \{ \} \! \. \| \> \< \^ \$ \\`，以及插件自己加的 `\字母`、`\字母[…]`、`\字母<…>`。方括号里允许嵌套一层，例如 `\V[\V[3]]`。
- **每次出现单独编号**，同样的控制码出现两次就是两个占位符。所以"不多不少"等于：译文里 1～n 每个编号正好出现一次。
- **冲突**：原文本来就有 `⟦` 或 `⟧` 时，这个字符自己也当控制码换掉，因此 `masked` 里不会有来路不明的括号。
- 真正的换行（U+000A）不换，留在文字里。
- 带显示文字的控制码（例如注音 `\r[漢字,よみ]`）整个保护，里面的文字不翻译。

例子：

| 类型 | 原文 | `masked` | `raw` 依次是 |
|---|---|---|---|
| dialogue | `\C[2]青い時計\C[0]を\!探そう` | `⟦1⟧青い時計⟦2⟧を⟦3⟧探そう` | `\C[2]`、`\C[0]`、`\!` |
| message | `%1は%2を見つけた！` | `⟦1⟧は⟦2⟧を見つけた！` | `%1`、`%2` |
| choice | `時計塔へ行く if(s[3])` | `時計塔へ行く⟦1⟧` | ` if(s[3])`（含前面的空格） |
| dialogue | `⟦印⟧を押す` | `⟦1⟧印⟦2⟧を押す` | `⟦`、`⟧` |

**还原**：把译文里的 `⟦n⟧` 换回第 n 个 `raw`。只对校验通过的译文还原。

### 5.2 显示宽度

单位是**半角**：一个全角字 = 2。逐个 Unicode 字符（不是 UTF-16 码元）算：

1. 匹配 `ZERO_WIDTH`（控制字符、组合符号、零宽字符、独立的浊音符）：0；
2. 匹配 `HALF_WIDTH`（ASCII 可见字符和空格、半角片假名）：1；
3. 其他全部：2。`…`、`—`、弯引号按中文字体的显示算全角。

占位符按 `Placeholder.width`：

| 控制码 | 宽度 |
|---|---|
| `\I[n]` 图标 | 3 |
| `\V[n]` 变量 | 4 |
| `\N[n]` 角色名 | 提取时 `Actors.json` 里这个角色名字的宽度；找不到或为空是 8 |
| `\P[n]` 队员名、`%1` 这类参数 | 8 |
| `\G` 货币 | `System.json` 里 `currencyUnit` 的宽度 |
| `\\` | 1 |
| 原文自带的 `⟦`、`⟧` | 2 |
| 其他（颜色、停顿、字号、选项条件、插件控制码） | 0 |

一行的宽度 = 普通字符之和 + 占位符宽度之和。多行单元逐行算，换行符本身不算。

例：`ＡAあ1` = 2 + 1 + 2 + 1 = **6**；`\C[2]ＡAあ1\C[0]` 也是 6；`\I[5]ＡAあ1` 是 9。

### 5.3 每行上限 `maxWidth`

```text
boxWidth = uiAreaWidth − 8
对话、说话人 = floor((windowWidth − 24 − margin) × 2 ÷ fontSize)
选项、滚动文字、说明、战斗消息 = floor((boxWidth − 24 − 16) × 2 ÷ fontSize)
名称、系统用语 = null（不检查）
```

| 值 | 从哪里读（按顺序） |
|---|---|
| `uiAreaWidth` | `System.json` 的 `advanced.uiAreaWidth`；没有是 816 |
| `windowWidth` | `js/plugins.js` 里启用的 `NRP_MessageWindow` 的 `WindowWidth`（必须是纯数字）；没有是 `boxWidth` |
| `fontSize` | 对话：同一插件的 `MessageFontSize`（纯数字）；没有就用 `advanced.fontSize`；再没有是 26。其他类型：`advanced.fontSize`，没有是 26 |
| `margin` | 101 的脸图文件名（`parameters[0]`）非空：164；否则 4 |

- `gt init --line-width <n>` 直接指定对话、说话人的上限，盖过上面的计算（有没有脸图都用它）。
- 原文本来就有更宽的行时，上限取原文最宽那一行，不让译文比原文更严。
- `js/plugins.js` **不执行**：取第一个 `[` 到最后一个 `]` 之间的文字，用 `JSON.parse`。读不出来就用默认值，并在提取报告的 `warnings` 里写一条。
- `\{`、`\}`、`\FS[n]` 改字号不计入。

例：全部用默认值，对话是 `(808 − 24 − 4) × 2 ÷ 26` = **60**（30 个全角字），带脸图是 47，说明是 59。窗口宽 1000、字号 28 时，对话是 69。

判定：行宽 ≤ `maxWidth` 通过，大 1 就不通过。

## 6. 提取（P2b1-06、07）

### 6.1 读文件

- 游戏目录下要有 `data/System.json`，并且里面有 `advanced` 对象，才认作 RPG Maker MZ；否则退出码 3。
- 只读。JSON 开头的 BOM 去掉。读 `data/` 下的 `Map<三位数>.json`、`CommonEvents.json`、`Troops.json` 和 6.4 的数据库文件。缺文件（地图除外，有几张读几张）或解析失败：报出文件名，退出码 3，不写数据库。
- 提取顺序就是 `ordinal` 的顺序：`Speaker`（按第一次出现的先后）→ 数据库（按 6.4 表的顺序）→ `System` → 公共事件 → 地图（编号从小到大，事件按 `id`，页按下标）→ 敌群。

### 6.2 事件指令

| 指令 | 处理 |
|---|---|
| 101 + 401 | 对话块，见 3.2、6.3 |
| 105 + 405 | 滚动文字，一个单元 |
| 102 | `parameters[0]` 的每个选项一个单元，同一个 102 是一组（`group` 是 102 的地址，不带 `/o…`） |
| 402 | 和 102 的文字重复，不提取 |
| 357 插件指令、355 / 655 脚本 | 只统计，不提取（6.5） |
| 其他 | 忽略 |

去掉控制码和空白以后什么都不剩的正文、选项、字段不产生单元，计入 `skipped` 的 `blank`。对话块整块没有产生单元时，它的全部行计入 `blankLines`。

`breakBefore`：同一个指令列表里，上一个单元的指令和这个单元的指令之间出现过 `SCENE_BREAK_CODES` 里的指令。列表的第一个单元、说话人、数据库和系统用语都是 `false`。

### 6.3 说话人

"去码"指去掉 `CONTROL_CODE` 匹配的内容，再去掉首尾空白。按顺序判断，命中就停：

| 顺序 | 条件 | 说话人 | 正文 |
|---|---|---|---|
| 1 | 101 的 `parameters[4]` 去掉空白后非空 | 这个名字 | 全部 401 行 |
| 2 | 项目设置 `speakerFromFirstLine` 是 `true`；401 至少 2 行；第二行去码后匹配 `SPEAKER_NEXT_LINE`；第一行是"名字行" | 第 0 行原文 | 第 1 行起 |
| 3 | 其他 | `null` | 全部 401 行 |

**名字行**，满足任一条：

- 去码后为空，并且含 `\N[n]`（不分大小写），例如 `\n[1]`、`\C[3]\n[1]`；
- 去码后不为空、不超过 16 个字符、不含 `。、！!…「」『』`。`？？？` 算名字。

核对表（都是自编的；101 的名字字段除第一条外都为空；`/` 表示换到下一个 401）：

| 401 的内容 | 说话人 | 正文单元 |
|---|---|---|
| 名字字段 `灯台守`；`「今夜は霧が深い。」` | `灯台守` | `l0`，1 行 |
| `星灯りの案内人` / `「青い時計を探そう。」` | `星灯りの案内人` | `l1`，1 行 |
| `\n[1]` / `「白い歯車もね。」` | `\n[1]` | `l1`，1 行 |
| `\C[3]灯台守\C[0]` / `「道は` / `　二つある。」` | `\C[3]灯台守\C[0]` | `l1`，2 行 |
| `「青い時計を` / `　探そう。」` | `null` | `l0`，2 行 |
| `「誰かいる？」` / `「……いない。」` | `null`（第一行含 `「`） | `l0`，2 行 |
| `静かな夜、彼は言った。` / `「帰ろう。」` | `null`（第一行含标点） | `l0`，2 行 |
| `星灯りの案内人`（只有一行） | `null` | `l0`，1 行 |
| `星灯りの案内人` / `歯車が止まった。` | `null`（第二行没有引号） | `l0`，2 行 |

**说话人怎么翻译**：

- 对话单元的 `speaker` 存原文（含控制码）。从第一行认出来的加标记 `speaker_line`。
- 每个不同的说话人原文一个 `speaker` 单元，地址 `Speaker/<哈希>`，只翻译一次。每个说话人单元**自己一组**，`group` 就是它的地址，所以人多时照常按 40 行分成几个场景。`maxWidth` 用没有脸图的对话上限。
- 去码后为空、只由控制码组成的说话人（`\n[1]`）不产生 `speaker` 单元：名字来自 `Actors/<n>/name`。发给模型时换成这个角色的名字。

### 6.4 数据库和系统用语

每个条目跳过 `null`，`id` 用条目自己的 `id`。一个条目的全部字段是一组（`group` 是 `<文件>/<id>`）。

| 文件 | 字段 → 类型 |
|---|---|
| `Actors` | `name`、`nickname` → name；`profile` → description |
| `Classes` | `name` → name |
| `Items`、`Weapons`、`Armors` | `name` → name；`description` → description |
| `Skills` | `name` → name；`description` → description；`message1`、`message2` → message |
| `States` | `name` → name；`message1`～`message4` → message |
| `Enemies` | `name` → name |

`System.json`，类型都是 `system`，每个单元自己一组（`group` 是它的地址）：

| 字段 | 地址 |
|---|---|
| `gameTitle`、`currencyUnit` | `System/gameTitle`、`System/currencyUnit` |
| `elements`、`skillTypes`、`weaponTypes`、`armorTypes`、`equipTypes` | `System/elements/3` |
| `terms.basic`、`terms.commands`、`terms.params` | `System/terms/basic/0` |
| `terms.messages`（对象） | `System/terms/messages/levelUp` |

按表里从上到下、从左到右的顺序提取。条目里的 `note`、插件参数不提取。

### 6.5 只统计、不提取的内容

写进 `ExtractReport.skipped`，`gt extract` 和 `gt status` 都显示：

- **357**（`plugin_command`）：遍历 `parameters[3]` 的每个参数，按 `插件::指令.参数` 合计，`count` 是出现次数，`withJapanese` 是值里含日文字符（`JAPANESE`）的次数。没有参数的指令按 `插件::指令` 记一条，`withJapanese` 是 0。没见过的插件一样处理，不报错。
- **355、655**（`script`）：键 `355`、`655`。
- **地图显示名**（`map_name`）：键 `displayName`，只计非空的。
- **空白**（`blank`）：键是来源，例如 `401`、`102`、`Items.description`。按单元计，不按行。

例：`DTextPicture` 的 `dText` 参数 `text` 写着 `星灯り博物館`，`QuestSystem` 的 `StartQuestScene` 没有参数，未知插件 `ExamplePlugin` 的 `say` 参数 `line` 写着 `歯車の音`。结果是三条统计，**没有文本单元**：

```json
[
  { "source": "plugin_command", "key": "DTextPicture::dText.text", "count": 1, "withJapanese": 1 },
  { "source": "plugin_command", "key": "QuestSystem::StartQuestScene", "count": 1, "withJapanese": 0 },
  { "source": "plugin_command", "key": "ExamplePlugin::say.line", "count": 1, "withJapanese": 1 }
]
```

## 7. 合成测试游戏（P2b1-04）

位置 `test/fixtures/mini-mz/`，文字全部自编，目录里放 `SOURCE.md` 写明这一点。`data/` 放 MZ 格式的 JSON，`js/plugins.js` 放插件设置（只有设置，不放任何插件代码），`expected.json` 放期望的单元列表（`address`、`kind`、`source`、`speaker`、`lineCount`、`maxWidth`）和 `skipped`。必须包含：

| 类别 | 内容 |
|---|---|
| 说话人 | 6.3 核对表的 9 种，加一行 `？？？` / `「誰だ？」` |
| 行数 | 一块 1、2、3、4 行的 401；空白 401 |
| 控制码 | 5.1 列出的每一种；连续控制码；嵌套 `\V[\V[3]]`；带 `⟦⟧` 的原文；插件控制码 `\ac`、`\F[2]` |
| 选项 | 普通 102；带 `if(…)` 条件的；一个正好跨过 40 行的 102（检查不拆组） |
| 滚动文字 | 105 + 3 行 405 |
| 位置 | 两张地图；同一张地图两个事件；同一事件两页；公共事件；敌群两页；`null` 事件和空列表 |
| 数据库 | 6.4 的每个字段至少一条；两行的说明；带 `%1` 的消息；两个条目同名 |
| 插件指令 | 6.5 的三种 |
| 长句和边界 | 正好等于 `maxWidth` 的一行；原文就超宽的一行；有脸图的对话 |
| 场景 | 一页 41 行以上且中间有 201；一页 41 行以上没有任何切分点；一页只有 1 行 |
| 窗口 | `plugins.js` 里 `NRP_MessageWindow` 宽 1000；测试里另外构造没有这个插件的和坏掉的 |

## 8. 场景和术语表（P2b1-08）

### 8.1 分场景

对每个 `container`，按顺序把**组**放进场景。`n` 是当前场景的行数（`lineCount` 之和），`k` 是下一组的行数：

1. 当前场景不为空，并且 `n + k > 40`：先关掉当前场景。
2. 否则，当前场景 `n ≥ 20`，并且这一组的第一个单元 `breakBefore` 为真：先关掉当前场景。
3. 把这一组放进当前场景。

列表结束时关掉最后一个场景。因此：

- 不跨事件页。一页只有几行就是一个小场景。
- 除非一个组自己就超过 40 行，场景不超过 40 行。超过的组单独成一个场景，不拆。
- 没有切分点的长页每满 40 行左右切一次，最后一段可能不到 20 行。

场景编号 `<container>#<序号>`，序号从 0 起。`Speaker`、数据库文件、`System` 的 `phase` 是 1，其他是 2。

### 8.2 前后文

`listContext(sceneId, 3, 2)`：同一个 `container` 里，场景前面紧挨着的 3 个单元、后面紧挨着的 2 个单元。只给原文（`masked`，去掉占位符）和说话人，不给译文：这样请求内容不取决于并发时谁先翻完。`phase` 1 的场景不给前后文。

### 8.3 术语表

**自动初稿**（提取时）：`Actors`、`Speaker`、`Enemies`、`Items`、`Weapons`、`Armors`、`Skills`、`States`、`Classes` 的 `name` 字段和 `speaker` 单元，去掉控制码和首尾空白。空的、不含日文字符的不收。

- 同一个原文只有一条。类别按 `TERM_CATEGORIES` 的顺序取靠前的。
- **译名**：`phase` 1 全部结束后，按 `ordinal` 从小到大，把已翻的译文（去掉占位符和首尾空白）填进 `target` 还是 `null` 的自动术语。同一个原文有几个单元时，先取和术语类别一致的，再取 `ordinal` 最小的。
- `origin` 为 `user` 的不覆盖。用户修改术语的入口在以后的里程碑。

**每次请求带哪些**：`target` 不为空，并且 `source` 出现在本次要翻的正文、说话人（`\N[n]` 已换成名字）或前后文里。按原文字符数从多到少、同长按码位排序，最多 60 条。

## 9. 请求、提示词和解析（P2b1-10）

### 9.1 请求正文

`messages` 固定两条：`system` 是 9.2 的提示词，`user` 是一个 `TranslationRequest` 的 JSON（`JSON.stringify`，不缩进）。例子（为了好读加了缩进）：

```json
{
  "glossary": [
    { "source": "星灯りの案内人", "target": "星灯引路人" }
  ],
  "context_before": [
    { "text": "霧が晴れて、塔の影が見えた。" }
  ],
  "items": [
    {
      "id": 1,
      "kind": "dialogue",
      "speaker": "星灯りの案内人",
      "max_width": 60,
      "text": "「⟦1⟧青い時計⟦2⟧を探そう。」"
    },
    {
      "id": 2,
      "kind": "choice",
      "max_width": 59,
      "text": "時計塔へ行く"
    }
  ],
  "context_after": []
}
```

- `id` 在每次请求里从 1 连续编号；调用方记住编号和地址的对应关系。重翻时只带没通过的单元，**重新从 1 编号**。
- `max_width` 就是单元的 `maxWidth`（半角单位，不换算），和第 10 节校验用的是同一个数；`maxWidth` 是 `null` 时不带。
- `speaker` 是去掉控制码的名字，`\N[n]` 换成角色名；没有说话人时不带这个字段。
- 正文里的 `\N[n]` 照常是占位符，不换成名字。
- 重翻时加 `fix`，例如 `[{ "id": 1, "problem": "占位符不对：缺少 ⟦2⟧" }]`。**`fix.id` 是这一次请求里的新编号**，和同一次的 `items` 对应，不是上一次的编号。例：上一次的 1、2、3 里只有 3 没通过，这一次它是 `items` 里的 1，`fix.id` 也是 1。

期望的返回：

```json
{
  "items": [
    { "id": 1, "text": "「去找⟦1⟧蓝色时钟⟦2⟧吧。」" },
    { "id": 2, "text": "去钟楼" }
  ]
}
```

### 9.2 提示词骨架（`system`）

```text
你是游戏文本翻译。把 items 里每一条的 text 从日文翻译成简体中文。

规则：
1. 只返回一个 JSON 对象：{"items":[{"id":1,"text":"译文"}]}。不要解释，不要代码块。
2. items 里有几条就返回几条，id 一一对应，不合并、不拆分、不遗漏。
3. ⟦1⟧ 这样的记号是程序控制码。每个记号在译文里必须正好出现一次，不改、不增、不删，可以随语序移动。
4. 保留口语、语气和说话人的性格；引号沿用原文的写法。
5. glossary 里的词必须用给定的译名。
6. 换行用 \n。有 max_width 时，每一行的宽度不超过它：全角字和全角标点算 2，半角字符算 1，⟦1⟧ 这样的记号不算。换行位置可以和原文不同。
7. context_before、context_after 只帮助理解，不要翻译。
8. 有 fix 时，说明上一次译文有问题，这次要改正。
9. 如果你不能翻译，直接用一句话说明，不要返回 JSON。
```

第 9 条让拒答容易识别。提示词里不写模型名，也不写任何游戏的专有内容。

### 9.3 解析返回

输入是 `ok` 结果的 `content` 和这次请求的条数 n。按顺序：

1. 去掉 BOM 和首尾空白。整段被一个 Markdown 代码块包住时（带不带 `json` 标记都算），取里面的内容。
2. `JSON.parse`。**成功就不做拒答判断**，译文里出现"拒绝""抱歉"不受影响。
3. 解析失败：取前 200 个字符，匹配 `REFUSAL_PATTERNS` 任一条 → `refused`；否则 → `invalid`，`bad_json`。
4. 必须是对象，`items` 是数组，每个元素有整数 `id` 和字符串 `text`；不符合 → `bad_json`。多余字段忽略。
5. `id` 必须正好是 1～n 各一次，顺序不限。缺、多、重复 → `invalid`，`id_mismatch`。
6. 每个 `text` 的 `\r\n` 换成 `\n`，其他不动 → `ok`。

`bad_json` 和 `id_mismatch` 是**整次请求**不通过：漏一条或并一条时，后面的编号很可能都错位了，不能只救一部分。

例子（n = 2）：

| 返回 | 结果 |
|---|---|
| 9.1 的期望返回 | `ok`，2 条 |
| 只有 id 1 / 多出 id 3 / 两个 id 1 | `id_mismatch` |
| `{not-json` | `bad_json` |
| `我无法完成此翻译请求。` | `refused` |
| `他说：不要拒绝这次邀请。` | `bad_json`（不是拒答句式） |
| `{"items":[{"id":1,"text":"我无法完成。"},{"id":2,"text":"好"}]}` | `ok`，台词本身就可能这样写 |

## 10. 校验（P2b1-11）

`validateTranslation(unit, text)` 对单条译文按顺序检查，返回第一个问题和说明，没有问题返回 `null`。

| 顺序 | 问题 | 判定 |
|---|---|---|
| 1 | `empty` | 去掉占位符和空白以后为空。（原文也这样的不会产生单元，所以没有例外） |
| 2 | `placeholder_mismatch` | 用 `PLACEHOLDER` 找出全部编号，必须是 1～n 各正好一次；去掉它们以后，还能匹配 `CONTROL_CODE` 的也不通过（模型自己加了控制码或单独的括号）。`message`、`system` 再查 `MESSAGE_ARG`，`choice` 再查 `CHOICE_CONDITION`。顺序不检查 |
| 3 | `same_as_source` | 译文和 `masked` 去掉首尾空白以后完全一样，**并且原文含假名**（`KANA`）。纯符号、数字、英文、只有汉字的原文允许一样，例如 `!?`、`HP`、`勇者` |
| 4 | `line_too_long` | `maxWidth` 不为 `null`，按 `\n` 分行，有一行的宽度 > `maxWidth` |

不检查行数：译文比原文多几行，由游戏内插件换行或缩小字号。

例子（原文 `⟦1⟧青い時計⟦2⟧`，两个占位符宽度都是 0，上限 12）：

| 译文 | 结果 |
|---|---|
| `⟦1⟧蓝色时钟⟦2⟧`（宽 8） | 通过 |
| `⟦1⟧蓝色时钟`、`⟦1⟧蓝色⟦2⟧时钟⟦2⟧`、`⟦1⟧蓝色时钟⟦2⟧⟦3⟧` | `placeholder_mismatch` |
| `⟦1⟧⟦2⟧` | `empty` |
| `⟦1⟧青い時計⟦2⟧` | `same_as_source` |
| `⟦1⟧蓝色的旧时钟⟦2⟧`（宽 12） | 通过 |
| `⟦1⟧蓝色的旧时钟!⟦2⟧`（宽 13） | `line_too_long` |

## 11. OpenAI 兼容客户端（P2b1-09）

### 11.1 请求

`POST <baseUrl>/chat/completions`

| 项 | 内容 |
|---|---|
| 请求头 | `Content-Type: application/json`；有令牌时 `Authorization: Bearer <令牌>`；加上配置里的 `headers`（默认 `X-Helper-Task: translate`） |
| 正文 | `model`、`messages`、`stream: false`；`temperature`、`max_tokens` 只在配置了时带。不带 `tools` |
| 重定向 | 不跟随（`redirect: 'manual'`），3xx 算 `bad_request`，免得令牌被带到别的地址 |
| 返回正文 | 最多 8 MB，超过算 `protocol` |

**超时**：`timeoutMs` 从**每次** HTTP 请求发出时算起，到正文读完为止。用注入的时钟计时，走到 `timeoutMs` 那一刻就算超时并中止连接；之后到达的数据丢弃，不改变结果。排队时间不算，因为排到了才发请求。

### 11.2 结果分类

从上往下，第一个符合的就是结果：

| 顺序 | 条件 | 结果 |
|---|---|---|
| 1 | 配置 `enabled: false` | `disabled`，不发请求，`httpTries` = 0 |
| 2 | 调用方的 `signal` 中止 | `error` / `cancelled` |
| 3 | 到了 `timeoutMs` | `timeout` |
| 4 | 连不上、断开、正文没读完就断 | `error` / `network` |
| 5 | 非 2xx，`error.code` 是 `refused`、`content_filter`、`content_policy_violation` | `refused` |
| 6 | 非 2xx，`error.code` 是 `model_disabled` | `disabled` |
| 7 | 非 2xx，`error.code` 是 `quota_exhausted`、`insufficient_quota`；或者状态码 402 | `quota_exhausted` |
| 8 | 非 2xx，`error.code` 是 `upstream_timeout`；或者状态码 408、504 | `timeout` |
| 9 | 401、403 | `error` / `auth` |
| 10 | 404 | `error` / `not_found` |
| 11 | 429 | `error` / `rate_limited` |
| 12 | 5xx | `error` / `server` |
| 13 | 其他非 2xx | `error` / `bad_request` |
| 14 | 2xx，外层不是合法 JSON，或者没有 `choices[0].message` | `error` / `protocol` |
| 15 | 2xx，`finish_reason` 是 `content_filter`，或者 `message.refusal` 是非空字符串 | `refused` |
| 16 | 2xx，`content` 不是字符串，或者是空串 | `error` / `protocol` |
| 17 | 其他 2xx | `ok` |

- 只看 `error.code`，不看 `error.type`：有的网关把所有失败都写成同一个 `type`。`error.code` 不是字符串、或者正文不是 JSON 时当作没有。
- 不依赖网关自己加的字段（例如 `helper_result`），普通服务没有它也一样能分类。
- `finish_reason` 是 `length` 时仍是 `ok`；内容被截断，解析时会得到 `bad_json`。
- **停用只有两种来源**：本地 `enabled: false`，或者服务明确返回 `model_disabled`。普通 OpenAI 服务没有统一的停用信号，401、404 不当成停用。
- `usage` 缺失，或者里面的数不是非负整数：对应的值是 `null`，结果仍是 `ok`。只缺 `total_tokens` 时取另外两个之和。
- `detail` 写服务返回的 `error.message`，先把令牌原文替换成 `***`，再截到 500 个字符。

### 11.3 HTTP 重试

| 项 | 约定 |
|---|---|
| 会重试的 | `network`、`server`、`rate_limited`、`protocol` |
| 不重试的 | 其他全部，包括 `timeout`、`refused`、`quota_exhausted`、`disabled` |
| 次数 | 最多再试 2 次，等 1 秒、3 秒 |
| `Retry-After` | 是秒数时，等待取它和计划等待中较大的，最多 60 秒 |
| 怎么等 | 一律用注入的 `clock.sleep(ms, signal)`，取消时立刻停；测试用假时钟，不真等 |
| **`x-should-retry: false`** | **一律不重试**，不管状态码是什么：上游已经重试过了 |
| `x-should-retry: true` | 不改变上面的规则 |

返回的是最后一次的结果。

### 11.4 对照例子

**网关**（自己会重试和换模型，失败时带 `x-should-retry: false`）。拒答的完整返回，HTTP 422：

```json
{
  "error": { "message": "synthetic refusal", "type": "helper_error", "param": null, "code": "refused" },
  "helper_result": { "outcome": "refused", "request_id": "req-0001", "provider": "synthetic", "model_name": null, "steps": [] }
}
```

| 网关返回 | 结果 | 再发几次 | 单元状态 / 问题 |
|---|---|---|---|
| 200，正文是合法译文 JSON，`usage` 12 / 4 / 16 | `ok`，token 12 / 4 / 16 | 0 | 校验通过 → `translated` |
| 200，没有 `usage` | `ok`，token 是 `null` | 0 | 同上；费用未知 |
| 422 `refused` | `refused` | 0 | `refused` / `refused` |
| 422 `model_disabled` | `disabled` | 0 | 保持 `pending`，不开问题，停止运行 |
| 422 `quota_exhausted` | `quota_exhausted` | 0 | 同上 |
| 502 `upstream_error` | `error` / `server` | 0（有 false 头） | `pending` / `request_error` |
| 504 `upstream_timeout` | `timeout` | 0 | `pending` / `timeout` |
| 400 `missing_task`；400 `invalid_request`（例如网关不允许这个任务用指定的模型） | `error` / `bad_request` | 0 | `pending` / `request_error`；连续 3 个场景这样就停止运行 |
| 404 `model_not_found` | `error` / `not_found` | 0 | 保持 `pending`，不开问题，停止运行 |

**普通 OpenAI 服务**。成功的完整返回，HTTP 200：

```json
{
  "id": "chatcmpl-0001",
  "object": "chat.completion",
  "model": "synthetic-model",
  "choices": [
    { "index": 0, "message": { "role": "assistant", "content": "{\"items\":[{\"id\":1,\"text\":\"蓝色时钟。\"}]}" }, "finish_reason": "stop" }
  ],
  "usage": { "prompt_tokens": 12, "completion_tokens": 4, "total_tokens": 16 }
}
```

| 普通服务返回 | 结果 | 再发几次 | 单元状态 / 问题 |
|---|---|---|---|
| 200，如上 | `ok`，token 12 / 4 / 16 | 0 | 校验通过 → `translated` |
| 200，`content` 是 `蓝色时钟。`（不是 JSON） | `ok`，解析得 `bad_json` | 0 | 重翻，一共最多 3 次，仍不行 → `validation_failed` / `bad_json` |
| 200，`finish_reason: "content_filter"` | `refused` | 0 | `refused` / `refused` |
| 200，`message.refusal` 非空、`content: null` | `refused` | 0 | 同上 |
| 400，`error.code: "content_filter"` | `refused` | 0 | 同上 |
| 本地 `enabled: false` | `disabled` | 一次都不发 | 保持 `pending`，不开问题，停止运行 |
| 429，`insufficient_quota` | `quota_exhausted` | 0 | 保持 `pending`，不开问题，停止运行 |
| 429，`rate_limit_exceeded` | `error` / `rate_limited` | 最多 2 | 仍失败：`pending` / `request_error` |
| 500、连接断开、外层 JSON 截断或乱码 | `error` / `server`、`network`、`protocol` | 最多 2 | 同上 |
| 401 | `error` / `auth` | 0 | 保持 `pending`，不开问题，停止运行 |
| 一直不返回，或者正文永远不结束 | `timeout` | 0 | `pending` / `timeout` |

## 12. 翻译调度（P2b1-12）

### 12.1 流程

```text
startRun（有 --retry-issues 时，登记运行以后再 resetFailed）
依次做 phase 1、phase 2：
  取这个 phase 里至少有一个 pending 单元、并且符合 --only 的场景，按 ordinal 排队
  最多 concurrency 个场景同时进行，先进先出；一个场景结束才取下一个
  这个 phase 的场景全部结束后才进下一个；phase 1 结束时填术语译名
finishRun
```

一个场景的处理（对象是场景里的 `pending` 单元）：

1. `startAttempt` → `complete` → 解析、校验 → `finishAttempt`（请求记录、单元、问题在一个事务里）。
2. 还有没通过、并且 `attempts < 3` 的单元，就带上 `fix` 马上重翻它们；场景一直占着并发名额，直到结束。
3. 中断后继续的单元可能 `attempts` 不同：同一次请求里一起发，各记各的次数。

| 结果 | 单元 | `attempts` | 之后 |
|---|---|---|---|
| `ok`，单条通过 | `translated` | +1 | 已有的未解决问题改成已解决 |
| `ok`，单条没通过，加完次数 < 3 | `pending`，不开问题 | +1 | 重翻 |
| `ok`，单条没通过，加完次数 = 3 | `validation_failed`，开问题，留最后的译文 | +1 | 不再请求 |
| `ok`，`bad_json` 或 `id_mismatch` | 这次请求的全部单元都按没通过处理 | +1 | 同上两行 |
| `refused`（客户端或解析得出） | 这次请求的全部单元 `refused`，开问题 | 不变 | 不重翻 |
| `timeout`；`error` 的 `network`、`server`、`rate_limited`、`protocol`、`bad_request` | `pending`，开问题 `timeout` 或 `request_error` | 不变 | 这个场景到此为止，下次运行再翻 |
| `disabled`、`quota_exhausted`；`error` 的 `auth`、`not_found` | `pending`，不开问题 | 不变 | 停止运行，`stopReason` 同名 |
| `error` 的 `cancelled` | `pending`，不开问题 | 不变 | 见 12.3 |

初次请求 + 最多 2 次重翻 = 每个单元每轮最多 3 次，不会有第 4 次。已有译文的单元不会再发送。

解析得出拒答句式时，`AttemptRecord.outcome` 记 `refused`；`bad_json`、`id_mismatch` 仍记 `ok`，`detail` 写原因。

### 12.2 停止

- 连续 3 个场景以 `timeout` 或 `error` 结束：停止，`service_unavailable`。任何一个场景拿到 `ok` 或 `refused` 就清零。按场景结束的先后计数。
- 停止时不再取新场景，已经在进行的场景做完手上这次请求并照常落库，不再重翻，然后 `finishRun('stopped')`。
- 单元保持 `pending`，下次 `gt translate` 继续。

### 12.3 中断

第一次 Ctrl+C：中止所有在途请求和等待，`finishRun('interrupted', 'user_cancelled')`，退出码 130。第二次 Ctrl+C 直接退出，由 4.3 的恢复办法收尾。每 30 秒和每次请求结束时更新 `heartbeat_at`；30 秒的间隔用 `clock.sleep`，时间用 `clock.now()`，测试用假时钟，不真等。

### 12.4 并发

默认 2，和网关常见的"每个模型并发 2"一致：开得更大只会在网关里排队，还会占掉超时时间。超时、取消、出错都立刻释放名额。例：并发 2、三个场景，前两个挂起时第三个不发请求；第一个超时后第三个马上开始。

## 13. 估算（P2b1-13）

对象是符合 `--only`、状态为 `pending` 的单元（有 `--retry-issues` 时再加上 `validation_failed` 和 `refused`）。公式里的系数在 `ESTIMATE`，单位是毫 token，全程整数，最后才取整一次。

```text
对一段 masked 文字：P = 占位符个数；去掉占位符后，W = 宽度为 2 的字符数，N = 其余字符数（含换行）
原文(t) = W × 1100 + N × 400 + P × 4000
译文(t) = W × 800  + N × 400 + P × 4000

一个场景：
  输入 = 900000 + Σ待翻单元 [原文(正文) + 原文(说话人) + 15000] + Σ前后文单元 [原文(正文) + 原文(说话人) + 15000]
  输出 = 10000 + Σ待翻单元 [译文(正文) + 12000]

总 token = ceil(Σ场景 × 1100 ÷ 1000000)          输入、输出各算一次；1100 ÷ 1000 是重翻余量，再除以 1000 换成 token
请求数   = ceil(场景数 × 1100 ÷ 1000)
费用     = ceil((输入 token × 输入单价 + 输出 token × 输出单价) ÷ 1000000)        单价是微美元 / 百万 token
耗时（秒）= ceil(请求数 × 每次秒数 ÷ 并发)
```

- 说话人为 `null` 时"原文(说话人)"是 0；有控制码时先去掉。前后文按 8.2，去掉占位符再算。
- 没有待翻单元时全部是 0。
- 每次秒数：`recentDurations(20)` 至少有 5 条时取中位数（偶数个取中间两个里大的），换成秒向上取整；否则 60。
- 费用：`metered` 才算；`subscription` 是 `null`，显示"不按量计费"；`unknown` 是 `null`，显示"没有配置价格"。
- **按量兜底费用**（`fallbackCostMicros`）：同一个费用式子，单价换成 `fallbackPrice`，同样向上取整。和 `pricing` 是哪一种无关：不按量计费时照样算。没有配置 `fallbackPrice` 时是 `null`，显示"未配置"，不写 0，也不写"不按量计费"。
- 实际费用用同一个式子，按每次请求的实际 token 算，逐次向上取整再相加。读不到 token 的那次是 `null`，计入 `tokenUnknown`，**不拿估算值顶替，也不当 0**。

例 1：一个场景，一个单元 100 个全角字、没有说话人和占位符，一条前文 20 个全角字：

```text
输入 = 900000 + (110000 + 15000) + (22000 + 15000) = 1062000 → × 1100 ÷ 1000000 = 1168.2 → 1169
输出 = 10000 + (80000 + 12000) = 102000 → × 1100 ÷ 1000000 = 112.2 → 113          （预期译文 80 字 = 80 token）
请求数 = ceil(1.1) = 2
```

例 2：输入 1200、输出 300，单价 2 美元和 8 美元 / 百万 token：`(1200 × 2000000 + 300 × 8000000) ÷ 1000000` = **4800 微美元**（0.0048 美元）。

## 14. 导出（P2b1-14）

### 14.1 文件

`<游戏目录>/gt/translations.json`，UTF-8，无 BOM，LF，`entries` 按 `ordinal`、`byHash` 按哈希排序。类型是 `TranslationsFile`：

```json
{
  "format": "gt-translations",
  "version": 1,
  "sourceLang": "ja",
  "targetLang": "zh-CN",
  "generatedAt": 1700000000000,
  "entries": {
    "Speaker/281cba0dd69e86d7": { "hash": "281cba0dd69e86d7", "text": "星灯引路人" },
    "Map012/ev5/p0/c23/l1": { "hash": "12e4d5143ceef2df", "text": "「去找蓝色时钟吧。」" },
    "Map012/ev5/p0/c31/l1": { "hash": "af8445f3ec5e9e9a", "text": "「去找\\C[2]蓝色时钟\\C[0]吧。\n　就在今晚。」" }
  },
  "byHash": {
    "12e4d5143ceef2df": "「去找蓝色时钟吧。」",
    "281cba0dd69e86d7": "星灯引路人",
    "af8445f3ec5e9e9a": "「去找\\C[2]蓝色时钟\\C[0]吧。\n　就在今晚。」"
  }
}
```

- 只写 `translated` 和 `manual`，控制码已还原。`pending`、`validation_failed`、`refused` 不写，计入 `missing`，绝不拿原文或没通过的译文充数。
- 使用方查找顺序：地址命中**并且** `hash` 和当前原文一致 → 用它；否则查 `byHash`；再没有就显示原文。
- **兜底表冲突**：同一个哈希有几种译文时，`manual` 优先；再取出现次数最多的；还相同取 `ordinal` 最小的。冲突的哈希数写进 `hashConflicts`。

### 14.2 写入保护

`assertExportTarget(gameDir, file)` 在建目录和写文件之前检查，不符合就抛 `ExportTargetError`（退出码 8）：

1. `file` 换成绝对路径后，父目录必须正好是 `<游戏目录的真实路径>/gt`，文件名必须是 `translations.json`。所以 `data/` 下的任何路径都被拒绝。
2. `gt` 已经存在时，必须是普通目录，它的真实路径仍是 `<游戏目录的真实路径>/gt`。符号链接或目录联接（例如指向 `data`）拒绝。
3. Windows 上路径比较不分大小写。

写法：先写同目录的 `translations.json.tmp`，再改名覆盖；失败时删掉临时文件，原来的导出文件不变。导出不碰 `gt/` 以外的任何文件。

## 15. `gt` 命令行（P2b1-15）

参数用 `node:util` 的 `parseArgs`，不认识的参数报错。**stdout 只放结果**；进度、提示、警告、数据目录说明、错误都写 stderr。

### 15.1 通用参数

| 参数 | 说明 |
|---|---|
| `--project <名字>`、`-p` | 用哪个项目（`init` 不用它）。省略时：数据目录下只有一个项目就用它；没有或有多个时报错并列出名字，退出码 2。写了但不存在，退出码 3 |
| `--json` | stdout 输出一个 `CommandOutput` JSON；不问问题 |
| `--help`、`-h` | 用法，退出码 0 |

`--only <列表>`（`estimate`、`translate`、`issues`）：逗号分隔的地址第一段，例如 `--only Speaker,Actors,Map012,Map013`。有一段在项目里不存在就报错，退出码 2。

### 15.2 子命令

| 命令 | 参数和默认值 | 做什么 | stdout（文字形式） |
|---|---|---|---|
| `gt init <游戏目录>` | `--name <名字>` 默认文件夹名；`--line-width <n>` 默认自动；`--no-speaker-line` 默认关 | 检查游戏目录，建项目和数据库，没有 `config.json` 时写一份默认的。不提取 | 项目名、游戏目录、每行上限、配置文件位置 |
| `gt extract` | — | 读游戏目录，写数据库 | 各类型单元数、对话行数、新增 / 改变 / 删除 / 沿用、没提取的内容统计 |
| `gt estimate` | `--only`；`--retry-issues` 默认关 | 估算，不联网，不改数据库 | 场景、请求、输入和输出 token、费用、按量兜底费用、耗时 |
| `gt translate` | `--only`；`--yes` 默认关；`--retry-issues` 默认关；`--concurrency <n>` 默认按配置 | 先打印估算，确认后翻译 | 估算、已翻 / 失败 / 拒答数、实际 token 和费用、停止原因 |
| `gt validate` | — | 用现在的规则重查 `translated` 和 `manual`。没通过的 `translated` 改成 `validation_failed` 并开问题，译文留在问题里；`manual` 只开问题，状态不变 | 检查数、没通过数 |
| `gt export` | — | 写 `gt/translations.json` | 文件、条数、缺少数、冲突数 |
| `gt status` | — | 只读 | 各状态和类型数量、问题比例、最近一次运行、没提取的内容统计 |
| `gt issues` | `--kind <问题类型>` 默认全部；`--only`；`--limit <n>` 默认 50，0 = 全部 | 列未解决的问题，只读 | 每行：地址、类型、说明 |

**确认**：`translate` 打印估算后在 stderr 问 `开始翻译？[y/N]`，只有 `y` 或 `yes`（不分大小写）才开始。没有 `--yes` 时，拒绝、直接回车、stdin 不是终端、用了 `--json`，都不发任何请求，退出码 7。`--yes` 只跳过这个问题，其他检查照做。待翻数为 0 时不问，直接结束，退出码 0（没有未解决的问题）或 5。

同一个项目正在翻译时（`runHealth` 是 `alive` 或 `stalled`），不打印估算也不问，直接报错，退出码 4。

`--retry-issues` 在**确认以后**才把 `validation_failed` 和 `refused` 改回 `pending`。

按量兜底费用显示金额，或者`未配置`。费用显示：`$0.0048`（微美元换算，四位小数，大于 0 又不足 0.0001 时显示 `<$0.0001`）、`不按量计费`、`没有配置价格`；有读不到 token 的请求时加一句"另有 n 次读不到 token，没有计入"。

文字输出例子（`gt estimate --only Map012`）：

```text
场景 12，单元 148，请求约 14 次
输入约 21000 token，输出约 4200 token
费用：不按量计费
按量兜底费用：约 $0.0756
耗时：约 7 分钟（按每次 60 秒、并发 2）
```

### 15.3 退出码

| 码 | 名字 | 什么时候 |
|---|---|---|
| 0 | `ok` | 成功 |
| 1 | `internal` | 程序自己的错误 |
| 2 | `usage` | 缺参数、参数不认识或取值不对、`config.json` 不合法、`baseUrl` 没填、令牌读不到、没说清用哪个项目 |
| 3 | `project` | 游戏目录不存在或不是 MZ、数据文件坏了、项目不存在、`init` 的项目已存在、数据库版本太新、还没 `extract` |
| 4 | `busy` | 同一个项目正在翻译，包括心跳停了但进程还在的（`translate`、`extract`、`validate` 会检查） |
| 5 | `issues` | 命令做完了，但有未解决的问题：`translate` 范围内还有；`validate` 有没通过的 |
| 6 | `service` | `translate` 中途停止：停用、额度用完、认证失败、模型不存在、连续失败 |
| 7 | `notConfirmed` | 没有确认，没开始翻译 |
| 8 | `output` | 导出目标不允许，或者写文件失败 |
| 130 | `interrupted` | Ctrl+C |

每个子命令可能的退出码（1 和 130 都可能，不列）：

| 命令 | 成功 | 缺参数或参数错 | 项目或输入错 | 其他 |
|---|---|---|---|---|
| `init` | 0 | 2 | 3 | — |
| `extract` | 0 | 2 | 3 | 4 |
| `estimate` | 0 | 2 | 3 | — |
| `translate` | 0 | 2 | 3 | 4、5、6、7 |
| `validate` | 0 | 2 | 3 | 4、5 |
| `export` | 0（有缺少的译文也是 0，数量写在输出里） | 2 | 3 | 8 |
| `status` | 0 | 2 | 3 | — |
| `issues` | 0（有问题也是 0） | 2 | 3 | — |

退出码 1、2、3、4、8：stderr 写一句说明，stdout 为空；加了 `--json` 时 stdout 是 `{ "ok": false, "exitCode": 3, "error": { "code": "not_rmmz", "message": "…" } }`，`error.code` 是小写下划线的短名。退出码 5、6、7、130 属于"有结果"：照常输出结果，`--json` 时 `ok` 是 `true`，`started` 说明有没有开始。

## 16. 假 OpenAI 服务（P2b1-09）

`test/support/fake-openai.ts` 的类型部分。这一块不放进 `src/contracts/`：

```ts
// test/support/fake-openai.ts
export type FakeEdit = 'drop_last' | 'extra_id' | 'duplicate_id' | 'drop_placeholder' | 'duplicate_placeholder' | 'empty_text' | 'echo_source' | 'too_long' | 'fenced';

export type FakeReply =
  /** 读懂请求里的 items，逐条返回能通过校验的译文；edit 再把它改坏（fenced 是加代码块，仍然合法） */
  | { type: 'translate'; usage?: boolean; edit?: FakeEdit }
  /** 200，content 原样返回 */
  | { type: 'content'; content: string | null; finishReason?: string; refusal?: string; usage?: [number, number, number] | null }
  /** 网关失败：带 helper_result 和 x-should-retry: false */
  | { type: 'gateway_error'; status: number; code: string; outcome: string }
  /** 普通服务失败 */
  | { type: 'http_error'; status: number; code?: string; headers?: Record<string, string> }
  /** 200，正文原样返回：截断的 JSON、乱码 */
  | { type: 'raw'; body: string }
  /** 收到请求就断开 */
  | { type: 'disconnect' }
  /** 一直不返回 */
  | { type: 'hang' }
  /** 返回响应头和一部分正文，然后永远不结束 */
  | { type: 'hang_body' }
  /** 等测试调用 release() 才按 then 返回，用来检查排队和迟到的响应 */
  | { type: 'gate'; then: FakeReply };

export interface FakeRequest {
  headers: Record<string, string>;
  body: { model: string; messages: { role: string; content: string }[]; stream?: boolean; [key: string]: unknown };
}

export interface FakeOpenAi {
  /** 到 /v1 为止 */
  baseUrl: string;
  requests: FakeRequest[];
  /** 当前还没返回的请求数，和出现过的最大值 */
  inFlight(): { now: number; max: number };
  /** 放行最早的一个 gate */
  release(): void;
  close(): Promise<void>;
}

/** 先问 route，返回 null 再依次用 replies；用完以后一直用 fallback，默认是 { type: 'translate' } */
export type StartFakeOpenAi = (options?: {
  replies?: FakeReply[];
  fallback?: FakeReply;
  route?: (request: FakeRequest) => FakeReply | null;
}) => Promise<FakeOpenAi>;
```

- 导出函数 `startFakeOpenAi: StartFakeOpenAi`，只监听 `127.0.0.1` 的随机端口。
- `translate` 的译文规则（固定，方便断言）：逐行处理，`译` + 这一行去掉占位符后的字符数 + 这一行的全部占位符。例：`⟦1⟧青い時計⟦2⟧` → `译4⟦1⟧⟦2⟧`。`usage` 默认有，是 100 / 20 / 120。
- 超时用注入的时钟：测试用 `hang` 加假时钟走到 999 ms（没超时）和 1000 ms（超时），不真等。

| 情况 | 怎么模拟 |
|---|---|
| 拒答（网关 / 普通服务 / 句式） | `gateway_error` 422 `refused`；`content` + `finishReason: 'content_filter'` 或 `refusal`；`content: '我无法完成此翻译请求。'` |
| 停用 | `gateway_error` 422 `model_disabled` |
| 额度用完 | `gateway_error` 422 `quota_exhausted`；`http_error` 429 `insufficient_quota` |
| 限流、服务端错误、认证、模型不存在 | `http_error` 429 `rate_limit_exceeded`、500、401、404 |
| 超时、卡死 | `gateway_error` 504 `upstream_timeout`；`hang`；`hang_body` |
| 断网 | `disconnect` |
| 乱码、截断 | `raw` |
| 译文不合格 | `translate` + `edit` |
| 读不到 token | `translate` + `usage: false` |
| 并发排队、迟到的响应 | `gate` + `inFlight()` |

## 17. 回归、验收和试跑的口径（P2b1-16、17、18）

### 17.1 `npm run verify`

依次跑类型检查、lint、测试、开源扫描；前一项失败也继续跑完，最后打印每项的结果。全部通过退出码 0，有一项没通过是 1。

lint 的代码规模规则：`max-lines` 400、`max-lines-per-function` 60，测试文件不限。

**开源扫描**（`scripts/oss-scan.ts`）：文件清单来自 `git ls-files`（已跟踪的）加 `git ls-files -o --exclude-standard`（还没提交的）。没有命中退出码 0，有命中 1，扫描本身出错 2。输出只写文件、行号、规则名，**不回显命中的内容**。

| 规则 | 判定 |
|---|---|
| `personal_path` | Windows 盘符路径、网络共享路径、类 Unix 系统的用户主目录路径。网址除外 |
| `token` | 常见令牌样式（`sk-`、`ghp_`、`github_pat_`、`xai-`、`Bearer ` 后面接 16 位以上字母数字）、私钥文件头。以 `sk-test-FAKE-` 开头的除外 |
| `game_text` | `test/fixtures/` 以外，一行里有一段连续 30 个以上的日文字符（假名、汉字、日文标点），其中假名至少 10 个 |
| `fixture_source` | `test/fixtures/` 下每个一级目录都要有 `SOURCE.md`，写明文字是自编的 |
| `forbidden_file` | `.env*`、`*.local.*`、数据库、日志、`*.jsonl`、图片、音频、`node_modules` |
| `private_word` | 环境变量 `GT_OSS_DENYLIST` 指向一个仓库外的文本文件，每行一个词，不分大小写。没设时打印"没有加载私有词表"，不算失败；设了但读不到算出错 |
| `license` | 读 `package-lock.json` 里每个包的协议。允许 MIT、ISC、BSD-2-Clause、BSD-3-Clause、Apache-2.0、0BSD、BlueOak-1.0.0；MPL-2.0 只允许出现在开发依赖里；其他都不通过 |

不该公开的词（内部系统、成员、账号、具体游戏名）只放私有词表，**不写进扫描脚本**：脚本自己也会公开。

### 17.2 验收口径

| 项 | 怎么算 |
|---|---|
| 覆盖 | 每个单元要么有译文，要么有一条未解决的问题：两者相加 = 全部单元。对话行：`bodyLines + speakerLines + blankLines` = `data/` 里 401 的总数 |
| 问题比例 | 有未解决问题的单元数（按地址去重）÷ 全部单元数，标准 ≤ 0.5%，显示两位小数 |
| 控制码 | 对全部 `translated` 还原后重新按 5.1 取控制码，和原文的多重集一致；错误数 0 |
| 断点续翻 | 杀进程前已翻的单元，续翻后 `translation`、`attempts`、`updated_at` 都不变，并且没有再出现在请求里 |
| 原文件不动 | `data/*.json` 逐个 SHA-256，前后一致，文件数也一致 |

注入拒答、坏 JSON 等错误时，问题比例按注入的数量核对，不套 0.5% 的标准。

### 17.3 试跑报告 `docs/reports/p2b1-trial.md`

公开版，不含原文、译文、游戏名、地图名和本机路径。字段：

| 字段 | 口径 |
|---|---|
| 范围 | 场景数、单元数、行数；`--only` 只写几张地图，不写编号 |
| 请求的模型 | 配置里的 `model`（网关是 `auto`）和任务头 `X-Helper-Task: translate` |
| 估算 / 实际 | 请求数、输入 token、输出 token、费用、耗时；误差 = (估算 − 实际) ÷ 实际，保留一位小数 |
| 读不到 token 的请求数 | `tokenUnknown`。大于 0 时，实际 token 写"至少 n"，不算误差 |
| 费用 | 按量付费写金额；不按量写"不按量计费"；价格未知写"未知"，不写 0 |
| 拒答率 | `refused` 单元数 ÷ 处理过的单元数（`translated` + `validation_failed` + `refused`） |
| 校验失败率 | `validation_failed` ÷ 同一个分母 |
| 整部 token | 输入、输出各算：`ceil(A × 试跑实际 ÷ 试跑估算)`。A 是试跑前不带 `--only` 的 `gt estimate` 结果，试跑估算是 `gt translate --only …` 打印的估算。读不到 token 的请求数大于 0 时不校准，直接用 A，并写明"未校准" |
| 整部费用 | 整部 token 按 `pricing` 算，口径同上面的"费用" |
| **按量兜底费用** | 整部 token 按 `fallbackPrice` 算：`ceil((输入 × 输入单价 + 输出 × 输出单价) ÷ 1000000)` 微美元，同第 13 节。不管试跑用的服务怎么计费，这一项都要有。没配单价写"未配置"，不写 0，不写"不按量计费" |

例：A 是输入 1000000、输出 250000；试跑估算 20000 / 5000，实际 24000 / 6000。整部 token 是 1200000 / 300000；兜底单价 2 美元和 8 美元时，按量兜底费用 = (1200000 × 2000000 + 300000 × 8000000) ÷ 1000000 = 4800000 微美元，即 $4.8000。

## 18. 每个文件导出什么

依赖一律从参数传入，测试才能换成假的。类型都在第 1 节；`Database` 是 better-sqlite3 的类型。

| 文件（`src/` 下） | 卡 | 导出 |
|---|---|---|
| `contracts/*.ts` | 01 | 第 1 节 |
| `paths.ts` | 02 | `resolvePaths(env, cwd): GtPaths`；`projectPaths(paths, name): ProjectPaths`；`checkProjectName(name): string \| null`（返回问题说明）；`listProjects(paths): string[]` |
| `config.ts` | 02 | `loadConfig(file): GtConfig`；`writeDefaultConfig(file): boolean`（已存在返回 `false`）；`readToken(source, configFile, env): string \| null`；`ConfigError` |
| `clock.ts` | 02 | `systemClock: Clock` |
| `store/db.ts` | 03 | `openDatabase(file, now): Database`（打开并迁移）；`migrate(db, migrations, now): void` |
| `store/units.ts` | 03 | `openStore(file, { clock, pid, probe: ProbeProcess }): ProjectStore`；`ProjectBusyError` |
| `store/runs.ts` | 03 | `probeProcess: ProbeProcess`；运行锁、运行和请求记录的读写，由 `units.ts` 组合进 `ProjectStore` |
| `text/hash.ts` | 05 | `hashText(text): string` |
| `text/placeholders.ts` | 05 | `mask(source, kind, names): { masked, placeholders }`，`names = { actors: Map<number, string>; currency: string }`；`restore(text, placeholders): string`；`stripCodes(source): string`；`stripPlaceholders(masked): string` |
| `text/width.ts` | 05 | `textWidth(text): number`；`lineWidths(masked, placeholders): number[]`；`countChars(masked): { wide, narrow, placeholders }` |
| `engines/rmmz/address.ts` | 06 | `mapList(map, event, page)`、`commonList(id)`、`troopList(id, page)`（指令列表地址）；`lineAddress(list, command, line)`；`choiceAddress(list, command, option)`；`speakerAddress(raw)`；`firstSegment(address)`；`isAddress(text)` |
| `engines/rmmz/events.ts` | 06 | `extractEvents(game: RmmzGame, { limits, speakerFromFirstLine }): { speakers: ExtractedUnit[]; units: ExtractedUnit[]; dialogueLines; skipped }` |
| `engines/rmmz/limits.ts` | 06 | `readLimits(game: RmmzGame, lineWidth: number \| null): LineLimits` |
| `engines/rmmz/database.ts` | 07 | `extractDatabase(game: RmmzGame, limits: LineLimits): { units: ExtractedUnit[]; skipped: SkippedItem[] }` |
| `engines/rmmz/load.ts` | 07 | `loadGame(dir): RmmzGame`（只读）；`GameDataError` |
| `pipeline/scenes.ts` | 08 | `planScenes(units: ExtractedUnit[]): { scenes: Scene[]; units: PlannedUnit[] }` |
| `pipeline/glossary.ts` | 08 | `draftTerms(units): GlossaryTerm[]`；`fillTerms(store, now): number`；`pickTerms(terms, texts: string[]): GlossaryTerm[]` |
| `model/client.ts` | 09 | `createClient({ endpoint, token, fetch, clock }): ModelClient` |
| `pipeline/prompt.ts` | 10 | `buildMessages({ units, context, terms, actorNames, fixes }): ChatMessage[]`；`units[i]` 的编号是 `i + 1` |
| `pipeline/parse.ts` | 10 | `parseReply(content, count): ParseResult` |
| `pipeline/validate.ts` | 11 | `validateTranslation(unit: Pick<UnitRecord, 'kind' \| 'masked' \| 'placeholders' \| 'maxWidth'>, text): { problem: ValidationProblem; detail: string } \| null` |
| `pipeline/translate.ts` | 12 | `runTranslation({ store, client, clock, run, pricing, signal, onProgress }): Promise<RunRecord>` |
| `pipeline/issues.ts` | 12 | `unitOutcome(unit, result): UnitOutcome`（12.1 的表）；`problemText(problem, detail): string`（给 `fix` 和问题列表用） |
| `pipeline/estimate.ts` | 13 | `estimate(store, { only, retryIssues, concurrency, pricing, fallbackPrice }): Estimate`；`costMicros(usage, price: TokenPrice \| null): number \| null` |
| `export/translations.ts` | 14 | `buildTranslations(units, now): { file: TranslationsFile; missing: number; hashConflicts: number }`；`writeTranslations(gameDir, file): string`；`assertExportTarget(gameDir, file): void`；`ExportTargetError` |
| `cli/main.ts`、`cli/commands.ts` | 15 | `runCli(argv, io): Promise<ExitCode>`，`io = { env, cwd, stdin, stdout, stderr, clock, fetch }` |

`gt extract` 的组合顺序：`loadGame` → `readLimits` → `extractEvents`、`extractDatabase` → 按 6.1 的顺序拼起来（说话人、数据库和系统、事件） → `planScenes`、`draftTerms` → `applyExtraction`。

依赖方向（单向，不允许反过来）：

```text
contracts ← text ← engines
contracts ← store
contracts ← model
contracts、text、store、model ← pipeline
contracts、text ← export
以上全部 ← cli
```

## 19. 依赖

精确锁定版本（`package.json` 里不写 `^`、`~`），P2b1-01 一次装齐。协议是 2026-12-13 安装后从各包的 `package.json` 读的。

| 用途 | 包 | 版本 | 协议 |
|---|---|---|---|
| 运行 | `better-sqlite3` | 13.2.0 | MIT |
| 运行 | `zod` | 4.6.7 | MIT |
| 开发 | `typescript` | 6.0.3 | Apache-2.0 |
| 开发 | `vitest` | 5.1.2 | MIT |
| 开发 | `vite` | 8.4.2 | MIT |
| 开发 | `eslint` | 10.17.0 | MIT |
| 开发 | `typescript-eslint` | 8.75.0 | MIT |
| 开发 | `@types/node` | 24.19.5 | MIT |
| 开发 | `@types/better-sqlite3` | 9.6.0 | MIT |

- 来源都是 npm 官方仓库。核对：`npm view <包>@<版本> license`。
- 运行依赖树一共 3 个包（另一个是 `node-addon-api` 8.9.2，MIT），全部 MIT。
- 开发依赖树里有一个 MPL-2.0：`vite` 带来的 `lightningcss` 1.33.0（含各平台的二进制包）。它只在跑测试时用，不随本项目分发。没有 GPL、AGPL。
- `typescript` 不升到 7：`typescript-eslint` 8.75 要求低于 6.1。
- 参数解析用 `node:util`，HTTP 用自带的 `fetch` 和 `node:http`，哈希用 `node:crypto`，不另引库。

### 19.1 安装约定（P2b1-01）

- **仓库根目录的 `.npmrc` 必须有 `ignore-scripts=true`**：安装时不运行任何依赖包的安装脚本，直接用包里自带的预编译文件。没有这一行时，有锁文件的 `npm ci` 会去编译 `better-sqlite3`，没装编译工具的电脑上会安装失败。
- **`package.json` 不写钩子脚本**：`preinstall`、`postinstall`、`prepare`、`pretest`、`posttest` 以及其他 `pre…`、`post…` 都不写。上面的设置会让它们不运行，而且不报错。需要的步骤写成显式命令，例如 `npm run verify`，由它依次调用每一步。
- 以后有依赖确实需要运行安装脚本时，用一条显式命令单独运行那个包的，不去掉这个设置。
- **烟测**：在干净目录里 `npm ci` 以后，在仓库根目录运行下面的命令，期望输出 `SQLITE 42`，退出码 0：

  ```bash
  node -e "const D=require('better-sqlite3');const d=new D(':memory:');d.exec('create table t(a)');d.prepare('insert into t values (?)').run(42);console.log('SQLITE',d.prepare('select a from t').get().a)"
  ```

- 升级 Node 或 `better-sqlite3` 时重跑烟测；包里没有对应版本的预编译文件，就先不升级。

## 20. 每张卡对应哪些约定

| 卡 | 用到的章节 |
|---|---|
| P2b1-01 骨架 | 1 全部、17.1（lint 规则）、19（含 19.1 安装约定） |
| P2b1-02 路径和配置 | 1.3、2、18 |
| P2b1-03 项目数据库 | 1.1、1.5、4 |
| P2b1-04 合成测试游戏 | 1.7、5.1、6、7 |
| P2b1-05 控制码和宽度 | 1.2、3.3、5 |
| P2b1-06 事件提取 | 1.1、1.7、3、5.3、6.1～6.3、6.5 |
| P2b1-07 数据库提取 | 1.7、3.1、5.3、6.1、6.4、6.5 |
| P2b1-08 场景和术语表 | 1.1、1.2、8 |
| P2b1-09 客户端和假服务 | 1.4、11、16 |
| P2b1-10 提示词和解析 | 1.2、1.4、8.2、8.3、9 |
| P2b1-11 校验 | 1.2、5.2、5.3、10 |
| P2b1-12 翻译调度 | 1.5、4.3、8、9、10、11.2、12 |
| P2b1-13 估算 | 1.2、1.3（单价）、1.6、13 |
| P2b1-14 导出 | 1.6、3、5.1、14 |
| P2b1-15 命令行 | 1.6、2、15、18 |
| P2b1-16 回归和开源检查 | 17.1、19 |
| P2b1-17 端到端验收 | 4.3、7、12、16、17.2 |
| P2b1-18 真实试跑 | 2.2、11、13、15（`--only`）、17.2、17.3 |
