**Karabinerの設定済みのPCで、設定用スクリプトを生成**

構文:

```bash
$ /Applications/Karabiner.app/Contents/Library/bin/karabiner export > dir/filename.sh
```

例:

```bash
$ /Applications/Karabiner.app/Contents/Library/bin/karabiner export > ~/Desktop/karabiner-import.sh
```

**Karabinerをインストールした直後のPCで設定用スクリプトを実行して、設定をインポート**

構文:

```bash
sh dir/filename.sh
```

例:

```bash
sh ~/Desktop/karabiner-import.sh
```