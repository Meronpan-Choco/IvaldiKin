---
id: no-secrets-and-private-artifacts
name: No Secrets or Private Artifacts
mode: error
report: coderabbit
---

PR の追加・変更差分に、Public リポジトリへ含めるべきでない情報が含まれていないか検証してください。

- API キー、トークン、パスワード、秘密鍵、実値が入った `.env` ファイル
- 個人端末の絶対パス（ユーザー名を含むパス等）や、非公開のメールアドレス・内部 URL
- リポジトリ外で管理すべき内部計画メモ・非公開仕様書の誤混入

上記が見つかった場合は該当ファイルと箇所を示して Fail、問題なければ Pass としてください。
