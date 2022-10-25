## 3行で

- 「フロントエンドのローカルにトラセンアプリのクレデンシャルがあり、それがバックエンドによってverifyされている状態」のことを「認証されている状態」と言う。
- ローカルにクレデンシャルを取得するまでの手段は42auth, パスワード認証など。
- 認証されている状態においては、WSが確立(provide)される。またユーザ情報も提供(provide)される。

## 認証状態と状態遷移

フロントエンドは、認証に関して次の6つの状態を取りうる:

- `Neutral`
  - *特定の条件を満たさない場合の*初期状態。
  - ローカルにクレデンシャルがあるなら`Validating`へ, そうでないなら`NotAuthenticated`に遷移する。
- `Validating`
  - クレデンシャルを検証している状態。
  - ローカルのクレデンシャルを検証用エンドポイント(`GET /auth/session`)に投げて`await`.
  - 検証に成功した場合は`Authenticated`, そうでないなら`NotAuthenticated`に遷移する。
- `Authenticated`
  - **「認証されている状態」。**
  - この状態になったら、WSの確立を試みる。
  - (TODO)失敗したら？
- `NotAuthenticated`
  - 認証されていないことが確定した状態。
  - **なんらかの操作**によりクレデンシャルが得られた場合は`Validating`または`Authenticated`に移行することがある。
- `NeutralAuthorizationCode`
  - **特定の条件を満たす場合の**初期状態。
  - 特定の条件とは「URLパラメータに認可コード`code=***`があること」。
  - すぐに`ValidatingAuthorizationCode`に遷移する。
- `ValidatingAuthorizationCode`
  - 認可コードの検証用エンドポイント`GET /auth/callback_ft`を呼び出して`await`.
  - 検証に成功した場合は`Authenticated`, そうでないなら`NotAuthenticated`に遷移する。

状態遷移は常在コンポーネント`<AuthChecker />`で行われる。

### 状態遷移図

<img src="https://user-images.githubusercontent.com/10496148/197787649-1a711493-46d1-4042-a472-b095ac78373f.png" width=800>

(点線の状態は一瞬で終わるやつ)\
(今の実装では`ValidatingAuthorizationCode`が成功すると直接`Authenticated`に飛ぶ)

## 認証操作

クレデンシャルを取得する操作。
本来はそれだけなのだが、今の実装はクレデンシャルのverifyまで1アクションで行っている。
(これはやめるべきだろうか？)

これらの操作は`NotAuthenticated`状態のときのみ実行できる。

- 42auth
  - ユーザの操作により42authの認可コードをもらい、これをバックエンドで**42apiのトークン**に交換してもらう。
  - **42apiのトークン**はユーザ情報の取得に使ったら用済みなので破棄し、あらためて**トラセンのトークン**を発行する。
    - (TODO: 本当に用済み?)
- パスワード認証
- 自己申告認証
  - 存在するユーザIDを入れたら即認証状態になる。





