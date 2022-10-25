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
  - 「認証されている状態」。
  - この状態になったら、WSの確立を試みる。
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


