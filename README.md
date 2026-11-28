# dotfiles

Ubuntu（デスクトップ・サーバ）用のdotfiles。AnsibleでOSと設定を整え、開発ツールは[mise](https://mise.jdx.dev/)で管理します。

## セットアップ

通常ユーザーで、このリポジトリのルートから実行します。

```bash
sudo apt update
sudo apt install -y ansible-core
ansible-playbook -i localhost, setup/playbook.yml --ask-become-pass
```

- 設定ファイルはリンクで配置するので、セットアップ後もリポジトリを残してください（配置先は任意）。
- リンク先に実ディレクトリがある場合は、内容を確認して退避してから再実行してください。
- 鍵がなければSSH鍵を生成し、パスフレーズを対話入力します（[SSH鍵とGitHub](#ssh鍵とgithub)）。
- 完了後はログインし直して、fishとDockerグループを反映します。

サーバでは`-e server=true`を付けると、GUI関連（フォント・Alacritty・デスクトップアプリ・GNOMEの設定・Meltype）を省きます。

```bash
ansible-playbook -i localhost, setup/playbook.yml --ask-become-pass -e server=true
```

内容とオプションは[playbook](setup/playbook.yml)・[変数](setup/vars.yml)・[miseの設定](mise/config.toml)を参照してください。

## 一部だけ実行する

`ansible-playbook -i localhost, setup/playbook.yml --tags <タグ>`で実行します。
`sudo`が必要なタグには`--ask-become-pass`を付けます。

| タグ | 内容 | sudo |
| --- | --- | --- |
| `ssh-keys` | SSH鍵を生成（既存の鍵は上書きしない） | |
| `system` | OSパッケージ | ✓ |
| `fonts` | Source Code Pro for Powerline（fontconfigが必要） | |
| `dotfiles` | 設定ファイルのリンク | |
| `mise` | miseと開発ツール（`dotfiles`と併用。サーバ以外ではAlacrittyも） | |
| `docker` | Docker Engine | ✓ |
| `ai-clis` | Codex CLI・Claude Code CLI | |
| `fish` | fishとプラグイン | ✓ |
| `desktop-apps` | Vivaldi・Slack・Orca（amd64） | ✓ |
| `terminal` | GNOMEの既定ターミナル（Ctrl+Alt+T）をAlacrittyに | ✓ |
| `meltype` | Meltypeを導入し、入力ソースを英語（US）・日本語（Meltype）に | ✓ |

## オプション

`-e`で[変数](setup/vars.yml)を上書きします。

```bash
# Dockerとログインシェルの変更を省く
ansible-playbook -i localhost, setup/playbook.yml --ask-become-pass \
  -e '{"install_docker": false, "set_fish_login_shell": false}'

# cargo-release・cargo-watchを追加（以後はmiseで管理）
ansible-playbook -i localhost, setup/playbook.yml --tags dotfiles,mise \
  -e install_rust_tools=true
```

## 更新

再実行すると未導入のものだけを補います。導入済みのものを更新するには以下を使います。

```fish
# mise管理のツールとfishプラグイン（fishで実行）
mise self-update --yes
mise upgrade --yes
fisher update
```

```bash
# AI CLI
ansible-playbook -i localhost, setup/playbook.yml --tags ai-clis -e update_ai_clis=true
# デスクトップアプリ
ansible-playbook -i localhost, setup/playbook.yml --tags desktop-apps --ask-become-pass \
  -e update_desktop_apps=true
```

Meltypeは[公式APTリポジトリ](https://github.com/yksr-melt/Meltype/blob/main/docs/LINUX.md)から入るので、通常のAPTで更新されます。
バージョンを固定する場合は`mise/config.toml`を編集してください。

## SSH鍵とGitHub

SSH接続用（`id_ed25519`）とGitHub認証用（`id_ed25519_github`）に別々の鍵を作ります。

- パスフレーズを空にする場合は、入力と確認でそれぞれEnterを押します。パスフレーズのない秘密鍵は、ファイルを入手されるとそのまま使われます。
- 生成中、パスフレーズは同じマシンの他のユーザーからプロセス引数として見える可能性があります。
- 秘密鍵（`.pub`が付かないファイル）は共有しないでください。
- gitは[git/personal](git/personal)の`core.sshCommand`でGitHub用の鍵を使うので、`~/.ssh/config`の設定は不要です。

公開鍵をGitHubに登録します。対話画面で`~/.ssh/id_ed25519_github.pub`を選びます。

```bash
gh auth login --git-protocol ssh --web
```

CLIで登録できない場合は、`cat ~/.ssh/id_ed25519_github.pub`の内容を
[GitHubのSSH鍵設定](https://github.com/settings/keys)の「New SSH key」から認証用として登録します。

最後に`ssh -i ~/.ssh/id_ed25519_github -o IdentitiesOnly=yes -T git@github.com`で確認します。初回はホスト鍵の指紋を
[GitHubの公開指紋](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints)と照合してください。
成功してもシェルは提供されないため、終了コードは1になります。

ほかのホストには`~/.ssh/id_ed25519.pub`を登録します。

## 確認

```bash
ansible-playbook -i localhost, setup/playbook.yml --syntax-check
ansible-playbook -i localhost, setup/playbook.yml --check --diff --ask-become-pass
```

チェックモードでは、ダウンロード・インストーラーの実行・パッケージ導入・サービス操作などは行いません。
ダウンロードやビルドが成功するかは通常実行で確認してください。

## 補足

- フォントの変更は、起動済みのAlacrittyを開き直すと反映されます。
- Meltypeは入力ソースを英語（US）と日本語（Meltype）の2つに置き換えます。初回導入後はログインし直してください。Linux版はプレビュー版です。
- AI CLIの初回認証は、起動後にそれぞれ行います。以前miseでCodexを導入していた場合は`mise uninstall codex`で旧版を削除してください。
- Codexの設定（`~/.codex`）は共有していません。
- Rust betaが必要なプロジェクトでは`mise use rust@beta`で個別に指定できます。
- ユーザーフォルダー名の英語化は自動実行しません。必要ならデスクトップセッションで`env LANGUAGE=C LC_MESSAGES=C xdg-user-dirs-gtk-update`を実行してください。
