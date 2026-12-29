# GoogleTest バージョン更新ガイド

## バージョンを更新する方法

1. タグが指すコミットを確かめます。リリースのページに記載されたコミットと一致しない場合は、更新を中止します。

   ```bash
   git ls-remote https://github.com/google/googletest.git refs/tags/v1.18.0 'refs/tags/v1.18.0^{}'
   ```

2. TARGET_GTEST_VERSION ファイルの、版を書いた行 (最後の行) を編集します。

3. 変更をコミット・プッシュします。

   ```bash
   git add TARGET_GTEST_VERSION
   git commit -m "Bump GoogleTest version to 1.18.0"
   git push
   ```

4. GitHub Actions が次の処理を自動実行します。
    - GoogleTest v1.18.0 をクローン
    - Linux/Windows 向けにビルド
    - ドキュメント (README.md、manual-build.md) を生成
    - すべての変更をコミット

## 確認事項

ワークフロー完了後、次の点を確認します。

- [ ] README.md にバージョン 1.18.0 が表示される
- [ ] manual-build.md にバージョン 1.18.0 が表示される
- [ ] lib/ ディレクトリに新しいビルドが含まれる
- [ ] include/ ヘッダーが更新される

## 利用側での更新の取り込み

このリポジトリを参照するワークスペースで更新を取り込んだ後は、最初に 1 回、ワークスペースのルートで `make` を実行します。

古い版のヘッダーで作った mock のライブラリと、新しい版の GoogleMock を一緒にリンクすると、同じ型の定義が食い違い、テストが異常終了したり終わらなくなったりするおそれがあります。1 つのディレクトリだけを `make` すると、依存先の mock のライブラリが古いまま残ることがあります。ルートの `make` は、依存の順にすべてを作り直します。

## 重要な注意事項

- **TARGET_GTEST_VERSION ファイルのみ** を編集してください
- README.md や manual-build.md は **直接編集しないでください** (自動生成されます)
- ドキュメントを更新する場合は、README.md.template または manual-build.md.template を編集してください

## ローカルでのドキュメント生成テスト

変更をプッシュする前に、ローカルでドキュメント生成をテストできます。

```bash
# ドキュメント生成スクリプトを実行
./.github/scripts/generate_docs.sh

# 生成されたドキュメントを確認
git diff README.md
git diff manual-build.md
```

## トラブルシューティング

### ワークフローが失敗する場合

- TARGET_GTEST_VERSION ファイルに記載されたバージョンが GoogleTest リポジトリに存在するか確認してください
- GoogleTest の正式なリリース タグ形式は `v1.X.X` です (例: v1.17.0, v1.18.0)

### ロールバック方法

誤ったバージョンを設定した場合は、次のように戻します。

```bash
# TARGET_GTEST_VERSION ファイルを以前のコミットに戻す
git log TARGET_GTEST_VERSION
git checkout <commit-hash> TARGET_GTEST_VERSION
git commit -m "Revert GoogleTest version to 1.17.0"
git push
```

ワークフローが自動的に旧バージョンで再ビルドします。
