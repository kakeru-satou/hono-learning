# Hono キャッチアップのまとめ

Go（net/http + GORM）で Todo API を作った経験をもとに、TypeScript の Web フレームワーク **Hono** を
8 ステップで学んだ記録（2026-10-20 〜 2026-11-06）。メモリ上の配列で Todo API と認証を作り、
最後に React（Vite）から型を共有して呼び出すところまで進めた。

- `my-app/` … Hono のサーバー（Node.js v24、`@hono/node-server`、ポート 4000）
- `front/` … React 19 + Vite のフロント（ポート 3000）。`hc` クライアントでサーバーを呼ぶ
- `補足メモ.md` … 学習中に出題された補足問題（問題文のみ）

使った主なもの: Hono 4 / zod 4 + `@hono/zod-validator` / `hono/jwt`・`hono/cookie` / bcryptjs /
Vitest / `hono/client`（RPC）/ Biome

---

## 目次

1. [Go の net/http との対応表](#1-go-の-nethttp-との対応表)
2. [セットアップと Hello World](#2-セットアップと-hello-world)
3. [ルーティング・パラメータ・JSON ボディ](#3-ルーティングパラメータjson-ボディ)
4. [ミドルウェア](#4-ミドルウェア)
5. [バリデーション（zod）](#5-バリデーションzod)
6. [エラーハンドリング](#6-エラーハンドリング)
7. [認証（JWT・cookie）](#7-認証jwtcookie)
8. [テスト（`app.request()` + Vitest）](#8-テストapprequest--vitest)
9. [RPC（`hc`）で React と型を共有](#9-rpchcで-react-と型を共有)
10. [つまずいたことの教訓](#10-つまずいたことの教訓)
11. [この先（持ち越し）](#11-この先持ち越し)

---

## 1. Go の net/http との対応表

| Go（net/http） | Hono | 違い・注意 |
|---|---|---|
| `http.NewServeMux()` | `new Hono()` | サーバーを動かすのは `serve()`（= `http.ListenAndServe`） |
| `http.Handler` | `app.fetch` | Web 標準の「`Request` を受け取り `Response` を返す」形 |
| `w` に書き込む | `c.json()` などで作った `Response` を **返す** | `return` を忘れると型エラー + 実行時 404 |
| `r.PathValue` / パスを切り出す | `"/:id"` と `c.req.param()` | |
| `Query().Get()` → 無ければ `""` | `c.req.query()` → 無ければ `undefined` | 「無い」と「空文字」を区別できる |
| `json.NewDecoder(r.Body).Decode()` | `c.req.json()` | 戻り値は `any`。実行時のチェックはない → zod |
| `next.ServeHTTP(w, r)` の前後 | `await next()` の前後 | 登録した **順** につながる（Go は包む順） |
| `context.WithValue` + 型アサーション | `c.set` / `c.get` + `Variables` の型 | キーのつづり違いも型エラー |
| エラーを戻り値で返し、Handler で `http.Error` | `throw` して `app.onError` で 1 か所で受ける | `c` を持たない層からでもエラーを返せる |
| ハンドラの panic をリクエスト単位で回復 | ハンドラの例外を受け止めて 500 | サーバーは落ちない |
| `map[K]V` + `ok` | `Record<K, V>` + `??` | |
| `reflect.DeepEqual` | `toEqual`（`toBe` は同じものか） | |
| 必要な分だけ interface を書く | 構造的型付け（必要な分だけ型を書けば渡せる） | |

---

## 2. セットアップと Hello World

```ts
// index.ts
serve({ fetch: app.fetch, hostname: "127.0.0.1", port: 4000 });
```

- `@hono/node-server` は Node.js の http サーバーと Web 標準の `Request` / `Response` をつなぐアダプター。
  `app` 側は Web 標準だけに依存するので、Bun や Cloudflare Workers でも同じコードが動く
- **ポートは固定する。** Vite は 3000 が使用中だとエラーにならず 3001 にずれる。
  また Hono は既定で `0.0.0.0` / `[::]`（全アドレス）、Vite は `[::1]` で待ち受けるので、
  同じ 3000 番で両方起動できてしまい、`localhost` と `127.0.0.1` で別のサーバーにつながる
- 全アドレスで待ち受けると同じ Wi-Fi の他の端末からも見える → `hostname: "127.0.0.1"` で絞る
  （`"localhost"` だと `::1` だけになる）

## 3. ルーティング・パラメータ・JSON ボディ

- `c.status(404)` はセットするだけで `void` を返す。ハンドラは Response を返すので `c.json(body, 404)` と書く
- `find` は見つからないと `undefined`（`null` ではない）、`filter` は 0 件でも `[]`。
  一覧・検索が 0 件でも **404 ではなく 200 で `[]`**
- 400 番台 = クライアントの間違い、500 番台 = サーバーの間違い
- `c.req.json<{ name: string }>()` の型は **自己申告**。`{"name":123}` が数値のまま保存され、
  後の GET の検索で `includes is not a function` → 500 になった（壊れたのは POST ではなく GET）
- `app.route("/api/todos", todoApp)` で分割。子は `"/"` と `"/:id"` だけ書けばよい
- `Number("abc")` は例外ではなく `NaN`。`"0x10"`・`"1e3"`・`" "` も数値になる
- import に `.js` と書くのは、ESM では拡張子が必須で、TS は import パスを書き換えないため
- `/api/todos/`（末尾スラッシュ）は既定では 404。`new Hono({ strict: false })` で同一視できる

## 4. ミドルウェア

```ts
export const timeMiddleware = createMiddleware(async (c, next) => {
  const start = Date.now();
  await next();                       // ここより前が「行き」、後ろが「帰り」
  c.header("X-Response-Time", `${Date.now() - start}ms`);
});
```

- **ルートより後ろに書いたミドルウェアは実行されない**（ハンドラが Response を返して終わる）
- `next()` を忘れると `Context is not finalized` で 500。`await` なしの `next()` は速いハンドラだと
  一見動き、遅いハンドラだと 500 → **`next()` には必ず `await`**
- `c.set` / `c.get` の型は `new Hono<{ Variables: { requestId: string } }>()` で決まる。
  型はインスタンスごとなので、`app.route()` の子にも同じ型を付ける。共通の型は別ファイル（`type.ts`）に
- `verbatimModuleSyntax: true` では型だけの import に `import type` が必要
- **CORS**
  - 同一オリジンポリシー = 別オリジンのレスポンスを JS に読ませないブラウザの制限。CORS = それをサーバーがヘッダーで緩める仕組み。ポートが違うだけで別オリジン
  - CORS エラーでもリクエストはサーバーに届いて実行されている → **CORS はサーバーを守る仕組みではない**
  - `Content-Type: application/json` の POST などはプリフライト（`OPTIONS`）が先に飛ぶ。
    `cors` は `OPTIONS` に `next()` を呼ばず 204 を返すので、後ろのミドルウェアは動かない → logger や計測は `cors` より前に置く
- リクエスト ID・処理時間には組み込み（`hono/request-id`、`hono/timing`）もある

## 5. バリデーション（zod）

```ts
.post("/", zValidator("json", createTodoSchema, validationHook), (c) => {
  const { name } = c.req.valid("json");   // 検証済みの値。Promise ではない
  ...
})
```

- TS の型はコンパイル時だけ。外から来るデータ（ボディ・パス・クエリ）は実行時に zod で確かめる。
  zod は「確かめる」だけでなく `trim` / `transform` で「整える」もする
- `parse` は失敗で例外、`safeParse` は `{ success, data / error }`（Go の `val, err :=` に近い）
- `z.coerce.number()` は中で `Number()` を呼ぶだけ → **文字列のまま `.regex(/^[0-9]+$/)` で確かめてから `.transform(Number)`** の 2 段階
- `z.infer<typeof todoSchema>` で型をスキーマから作れば、型と検証ルールがずれない。
  POST 用は `todoSchema.pick({ name: true })`
- 検証エラーの本文をそろえる hook は 1 つ書いて共有。別ファイルに出すと型の手がかりが無くなるので、
  使う分だけ（`success` と `error.issues`）をユニオン型で書く。zod 4 の error の型は `z.core.$ZodError`
- スキーマ（zod だけに依存、フロントとも共有できる）と hook（Hono のサーバー専用）はファイルを分ける
- `zValidator("json")` は `Content-Type: application/json` のときだけボディを読む。
  付けないと `{}` が渡り、原因を指さないエラーになる（`curl` の `-d` だけだと form 形式）
- 壊れた JSON は zod の前で Hono が `HTTPException(400)` を投げるので hook まで届かない

## 6. エラーハンドリング

```ts
app.onError((err, c) => {
  let status: ContentfulStatusCode;
  let message: string;
  if (err instanceof CustomError) {          // 自作の例外（子クラスを先に判定）
    status = err.status; message = err.message;
  } else if (err instanceof HTTPException) { // Hono が投げたもの
    status = err.status; message = errorMessages[err.status] ?? "リクエストを処理できませんでした";
  } else {                                   // 予期しないエラー。err.message は返さない
    status = 500; message = "予期せぬエラーが発生しました";
  }
  const isServerError = status >= 500;
  if (isServerError) console.error(requestId, err);
  return c.json({ requestId: isServerError ? requestId : undefined, message, errors: [] }, status);
});
```

- エラー応答は検証エラー・404・500 まですべて `{ message, errors }` の形にそろえた
- `app.notFound` は **トップレベルの `app`** に書く（子アプリの `notFound` は呼ばれない）
- `HTTPException` は Hono の既定だと `text/plain` で返る → JSON にするには `onError` が必要
- `err.status` は `instanceof HTTPException` で絞り込んだ後でしか使えない（ナローイング）
- Hono の例外と自分の例外を `message` の文字列やステータスで見分けない → **型（自作クラス）で見分ける**
- ログに残すのはサーバー側の問題（5xx）。502・503 もあるので `>= 500` で判定。
  `requestId` をログと本文の両方に入れると、問い合わせとログを突き合わせられる
- `Partial<Record<ContentfulStatusCode, string>>` にすると、ありえないステータスが型エラーになる
- `let` を `if` / `else if` / `else` のすべてで代入すれば、TS が「必ず値が入る」ことを確かめてくれる

## 7. 認証（JWT・cookie）

- **パスワード（bcrypt）**
  - `bcrypt.hash` は salt のため毎回結果が違う → `===` ではなく `bcrypt.compare` で照合
  - bcrypt は **先頭 72 バイト** しか使わない。上限は文字数でなく `TextEncoder` でバイト数を確かめる
    （`.max(24)` では絵文字 24 個 = 96 バイトが通り、後ろが違うパスワードでもログインできた）
  - 登録用とログイン用のスキーマは分ける（ルールを厳しくしたとき既存ユーザーが弾かれないように）
- **ユーザー列挙・タイミング攻撃**: ログイン失敗はどの場合も同じ 401。ユーザーがいなくても
  ダミーのハッシュで `compare` を必ず 1 回通し、応答時間をそろえる（実測で約 150 ms と 1 ms の差が出た）
- **JWT**
  - ペイロードは Base64URL で符号化されているだけで **暗号化ではない**。署名が保証するのは発行元と改ざんされていないこと
  - `exp` は「いつ切れるか」の時刻、cookie の `maxAge` は「あと何秒か」の長さ
  - `verify` は署名と期限だけを見る。ユーザーの存在は見ない
  - cookie を消しても、コピーされたトークンは期限まで使える → 短い有効期限 + リフレッシュトークン、または無効リスト
  - `payload.sub` は `unknown`。`String()` で変換せず `typeof` で絞り込む（`"undefined"` が認証を通った）
- **cookie**: `HttpOnly` / `Secure` / `SameSite=Lax`。本文にトークンは返さない
  - `HttpOnly` はトークンの持ち出しを防ぐが、XSS そのものは防がない。cookie は自動で送られるので CSRF に注意 → `SameSite`
- 組み込みの `jwt({ secret, cookie })` は `Authorization` ヘッダーを優先し、無いときに cookie を読む。
  例外は `HTTPException` なので `onError` でそろえられる
- `try` / `catch` は想定内の失敗を変換するときだけ、範囲は最小に。想定外は `onError` に任せる
- 認証は「誰か」、認可は「何をしてよいか」。id を変えるだけで他人のデータが読めるのが IDOR
- 秘密鍵は `.env` から読み、未設定なら起動時に落とす。本番は実行環境から環境変数を渡す

## 8. テスト（`app.request()` + Vitest）

```ts
let app: ReturnType<typeof createApp>;
beforeEach(() => { app = createApp(4); });   // テストごとに新しい app（bcrypt のコストも下げる）

test("GET /api/todos without Cookie", async () => {
  const res = await app.request("/api/todos");
  expect(res.status).toBe(401);
});
```

- サーバーを起動せず `app.request()` で呼べる。そのため **`app` を組み立てる `app.ts` と `serve()` するだけの `index.ts` を分ける**
- モジュールのトップレベルの変数はテスト間で残り、実行順で結果が変わる →
  配列を `createApp()` の中に移して毎回作る（Go でテストごとに DB を作り直したのと同じ）。
  **状態は関数の中、変わらないもの（定数・関数）は外**
- テストだけ設定を変えるなら環境変数より **引数（DI）**。本番は引数なしで呼ぶので小さい値が紛れ込まない
- ESM の `import` はファイルのほかのコードより先に実行される → テスト用の環境変数は `setupFiles` で入れる
- Vitest（esbuild）は型を取り除いて実行するだけ。型エラーも import の `.js` 忘れも見つけない → `tsc --noEmit` に任せる
- 中身は配列を直接見ず API（POST → GET）で外から確かめる。DB に置き換えてもテストはそのまま使える
- トークンの用意は、本物の登録・ログインを通す（流れまで確かめられるが遅い）か、`sign` で直接作る（速い）かを目的で使い分ける

## 9. RPC（`hc`）で React と型を共有

```ts
// サーバー: ルートをメソッドチェーンでつなぎ、戻り値の型を export する
return app.route("/api/todos", createTodoApp()).route("/api/auth", createAuthApp(saltRounds)).get("/", ...);
export type AppType = ReturnType<typeof createApp>;

// フロント: 型だけを import してクライアントを 1 つ作る
import type { AppType } from "../../../my-app/src/app";
export const client = hc<AppType>("http://localhost:4000", { init: { credentials: "include" } });
```

- ルートの型はメソッドチェーンの戻り値に積み上がる。**文として並べると戻り値が捨てられ、`hc` の型が `unknown` になる**
- `import type` はビルド結果から消える。`type` を外すとサーバーのコード（秘密鍵の読み込み、bcrypt など）がブラウザ用の JS に入りうる
- フロントとサーバーの `hono` のバージョンはそろえる
- `hc` は Response をそのまま返す。`$get()` の呼び出し忘れ・`res.json()` 忘れ・`await` 忘れは型で止まらないことがある
- **cookie を別オリジンに送る**: フロントは `credentials: "include"`、サーバーの `cors` は `credentials: true`。
  `origin: "*"` と `credentials` の組み合わせはブラウザが拒否する
- **オリジンはポートを含み、サイトは含まない。** `localhost:3000` → `localhost:4000` は CORS が必要だが同じサイトなので
  `SameSite=Lax` の cookie が送られる。`127.0.0.1` → `localhost` は別サイトで `Set-Cookie` が捨てられた（実験で確認）
- `cors` の `origin` は完全一致。ブラウザの `Origin` には末尾の `/` が付かない
- login を `await` せずに todos を呼ぶと、順番しだいで 200 / 401 が変わる（`WaitGroup` なしの goroutine と同じ競合）
- Vite の `server.proxy` や本番のリバースプロキシで同じオリジンにすれば、CORS も `credentials: "include"` も不要になる
- `StrictMode` は開発中だけ `useEffect` を 2 回動かして cleanup の書き忘れを見つける

---

## 10. つまずいたことの教訓

| つまずき | 教訓 |
|---|---|
| `find` の結果を `=== null` で判定して 404 が返らなかった | 見つからないときの値（`undefined`）を確かめる。`curl.exe -i` で実際に見る |
| `.transform((v) => { Number(v); })` で値が `undefined` | `{ }` を付けたアロー関数は `return` が必要 |
| `u, password` の書き間違いで、違うパスワードでもログインできた | 型エラーにならないミスはテストと手での確認で見つける |
| `String(payload.sub)` で `sub` なしのトークンが通った | `unknown` は変換せず `typeof` で絞り込む |
| `maxAge` に `exp` の時刻を渡して 500。しかもユーザーだけ保存された | 失敗しうる処理を終えてから保存する |
| エディタの自動 import で、関数が `JSON.stringify` で黙って消え `requestId` が本文から消えた | 実際にエラーを起こして本文を確かめる |
| 依存配列なしの `useEffect`、`await` なしの login | 非同期の順番と実行回数を意識する |
| `tsx watch` の再起動でメモリ上のデータが消えた | メモリ上のデータは再起動で消える前提で確かめる |
| CRLF で Biome が警告 | `.gitattributes`（`* text=auto eol=lf`）と `"files.eol": "\n"` |

## 11. この先（持ち越し）

- Todo をユーザーごとに分ける（認可）→ DB を入れるときに行う
- 検証エラーの `errors` に `path`（どの項目か）を入れる → フロントでフォームを作るとき
- DB（Drizzle + SQLite）とフロント（Vite）は、次のアプリ「天気に合わせた服装のおすすめアプリ」（weather-wear）の中で学ぶ
