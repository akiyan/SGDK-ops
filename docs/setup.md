# 導入と試験

SGDK は `bin/` にビルド済みの jar を同梱する作りなので、フォークを clone すれば直った `xgm2tool.jar` が入っている。

```sh
git clone --depth 1 --branch akiyan https://github.com/akiyan/SGDK.git sgdk
java -jar sgdk/bin/xgm2tool.jar song.xgm song.xgc   # ループが残る
```

## jar を作り直す

Java のソースから作り直すときは JDK 21（javac）を用意する。SGDK には ant や maven の設定がないので、
`tools/xgm2tool/src` と、共通クラスの `tools/commons/src` を一度に javac に通す。

```sh
find sgdk/tools/xgm2tool/src sgdk/tools/commons/src -name '*.java' > sources.txt
javac -nowarn -d classes @sources.txt
jar --create --file xgm2tool.jar --main-class sgdk.xgm2tool.Launcher -C classes .
```

変更前のソースから作った jar は、同梱の `bin/xgm2tool.jar` と同じ出力になる（同じ入力で XGC がバイト一致）。
これを先に確かめてから修正を入れると、ビルド手順の間違いと修正の効果を分けて見られる。

## 試験

| 確かめること | やり方 |
|---|---|
| 他のツールの XGM のループが残る | mml2vgm（`mvcx64`、Format=XGM2）で作った `.xgm` を XGC にして、`loop: N frames` が 0 でないこと |
| VGM からの経路が変わらない | 同じ `.vgm` を修正前後の jar で XGC にして `cmp` |
| 実機で鳴る | SGDK の `XGM2` 資源としてビルドし、曲が最後まで行ってから頭（またはループ点）へ戻ること |

## XGM Player に XGM2 の曲を追加する

XGM2 対応版の `sample/snd/xgm-player` では、従来の XGM と XGM2 の曲を同じ ROM に入れられる。
デモの先頭曲は XGM2、2 曲目以降は従来の XGM。mml2vgm で出力した XGM2 は、拡張子が `.xgm` でも `XGM2` 資源として登録する。

[本体の既定ブランチ `akiyan`](https://github.com/akiyan/SGDK/tree/akiyan/sample/snd/xgm-player)を使う。取得済みなら更新してからビルドする。

1. `sgdk/sample/snd/xgm-player/res/` に `song.xgm` を置き、同じ場所の `music.res` に追加する。

   ```text
   XGM2 my_song "song.xgm"
   ```

   `.vgm` から XGM2 に変換する場合は、代わりに `.vgm` を指定する。1 資源につき 1 曲を登録する。
   外部ツールが書いた `.xgm` のループを残すには、このフォークの `xgm2tool.jar` を使う。

2. `src/tracklist.c` の `musicTracks` に以下を追加する。タグがない場合はここで指定した名前を表示する。

   ```c
   { my_song, "My Song", Z80_DRIVER_XGM2 },
   ```

   挿入位置がプレイリストの順番になる。従来の XGM は `XGM` 資源と `Z80_DRIVER_XGM` の組み合わせを使う。
   このサンプルは ROM バンク切り替えを使わないので、ROM が 4 MiB を超えそうな場合はデモ曲を置き換える。

3. サンプルディレクトリで ROM をビルドする。JDK 21 を `PATH` に入れてから実行する。

   ```bat
   rem Windows（SGDK 同梱のツールを使う）
   cd sgdk\sample\snd\xgm-player
   ..\..\..\bin\make.exe -f ../../../makefile.gen release
   ```

   ```sh
   # Linux（使用する m68k-elf ツールチェーン向けの SGDK ライブラリと、
   # rescomp.jar と同じディレクトリのネイティブ xgmtool を用意しておく）
   cd sgdk/sample/snd/xgm-player
   make -f ../../../makefile.gen release
   ```

4. 生成された `out/rom.bin` をメガドライブ用エミュレーターまたは実機で開く。
   A で再生・一時停止・再開、B で停止、左右で曲送り、C 長押しで早送り。START＋左右で設定したループ回数は次の再生開始から適用される。
   START＋上下でテンポを調整できる。6 ボタンパッドの X・Y・Z は効果音を鳴らす。

XGM2 の曲はリストに `XGM2` と表示される。タグに時間情報がない場合は総時間を `--:--` と表示する。
XGM2 では Z80 負荷と 3 チャンネルの PCM 再生状態を表示し、FM・PSG のメーターと PCM の波形表示は従来の XGM のみ。
一時停止時、再生中の PCM はサンプルの終端まで鳴ることがある。
旧 GUI ツールの `xgmRomBuilder.jar` と SGDK が同梱するビルド済みの旧 ROM は更新していない。この手順で生成した ROM を使う。
