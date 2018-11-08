## プレフィックスキー入力前
* コマンドモード
```
C-b 
```
* ペインを入れ替え
```
C-b 「c-」 を押したまま 「o」
```

## プレフィックスキー入力後
* 上下にペインを分割
```
%
```
* 左右にペインを分割
```
"
```
* 次のペインへ移動
```
o
```
* 前のペインへ移動
```
;
```
* 今のペインを最大化・復帰
```
z
```
* スクロールモード
```
[
```

## mintty 使用中の便利機能
* フォルダをエクスプローラーで開く
```
Ctrl + 対象フォルダを「クリック」
```
* ファイルを実行
```
Ctrl + 対象ファイルを「クリック」
```
* ペインを選択
```
Shift + ペインを「クリック」
```
* ペインを調節
```
Shift + ペインを「クリックし、調整」
```

## マウス操作設定
*  「~/.tmux.conf」 or 「/etc/tmux.conf」に以下を記述
```
#マウス操作有効化
set-option -g mouse on

# スクロールアップでコピーモードON
bind-key -n WheelUpPane if-shell -F -t = "#{mouse_any_flag}" "send-keys -M" "if -Ft= '#{pane_in_mode}' 'send-keys -M' 'select-pane -t=; copy-mode -e; send-keys -M'"

# 最後までスクロールダウンするとコピーモードOFF
bind-key -n WheelDownPane select-pane -t= \; send-keys -M
```