# akiyan/SGDK の変更情報

| 項目 | 値 |
|---|---|
| 上流 | [Stephane-D/SGDK](https://github.com/Stephane-D/SGDK) |
| 上流基準 | `ef9292c`（`v2.11`） |
| 既定ブランチ | `akiyan` |
| 独自コミット | [`05fe69c`](https://github.com/akiyan/SGDK/commit/05fe69c1d2087909fd7acb736324bbfb70e69fb2) XGM2 の外部ツール由来ループを保持 · [`ed109b9`](https://github.com/akiyan/SGDK/commit/ed109b9881716a015fe718fbf88e1f7fd009f767) XGM Player の XGM2 対応 · [`50e2db3`](https://github.com/akiyan/SGDK/commit/50e2db383e6c4b90de6bba531ef2d0cf9aa44dee) XGM2 の符号化 PCM · [`77a495b`](https://github.com/akiyan/SGDK/commit/77a495b) PCM を 64 バイト境界から鳴らす |

## xgm2tool：他のツールが書いた XGM のループ点を残す

`xgm2tool` は VGM を読んだときだけ、コマンド列に**ループ開始印**（`LoopStartCommand`）を入れる。
XGC の書き出し、曲の長さ、XD3 タグは、すべてこの印からループを読む。

XGM ファイルはループを「最後のコマンド（`$FF dddddd`）のアドレス」として持つ。上流にはそれを印に戻す処理が
ないので、**他のツールが書いた XGM2 を読み込むとループが消え**、XGC にすると 1 回鳴って止まる曲になる。

未圧縮の XGM を読んだ後に、そのアドレスが指すコマンドへ印を付けるようにした（`XGM.restoreLoopStarts()`）。
圧縮ずみの XGM は上流にもともと「ループ点は復元できない」と注記があり、そちらは変えていない。

```java
// XGM.java（抜粋）
if (!packed)
{
    restoreLoopStarts();
    updateTimes();
}
```

FM と PSG の両方を見る。アドレスが `-1`（`0xFFFFFF`）のときはループなしとして何もしない。

- 変更したファイル：`tools/xgm2tool/src/sgdk/xgm2tool/format/XGM.java`（+59 行）、`bin/xgm2tool.jar`（再ビルド）
- 影響：VGM から変換する既定の経路は 1 バイトも変わらない（[検証](releases/2026-11-27.md)）

## XGM2：符号化した PCM を鳴らす（1 バイトで 2 サンプル）

効果音の PCM を ROM で半分にするため、`XGM2_playPackedPCMEx(..)` を加えた（引数は `XGM2_playPCMEx(..)` と同じ）。
1 バイトの符号が 2 サンプルの組を指し、組の表は符号が置かれた 32 KB のバンクの先頭 512 バイトに置く
（1 つ目のサンプルが `$000 + 符号`、2 つ目が `$100 + 符号`）。符号はその表を飛ばして並び、次のバンクへまたぐ音は
`$200` から続く。先頭は 64 バイト境界（128 サンプルごと。下の 2026-12-10 の変更から。それまでは 256 バイト境界）。

- ドライバ：PCM の引数のビット 5 を「符号化」にし、3 チャンネルとも通常速・半速で混ぜる。符号化のループは生の PCM の
  ループと同じく 1 周期よりわずかに長くし、出口で Timer A の印を消して次の待つ出力で合わせ直す（速さは生の PCM と 0.12% 以内）。
- 空き：起動時の初期化を FM のコマンドの環状バッファ（`$1A00`）へ移した。
- 負荷：曲と 1 つの音なら、生でも符号化でも曲は遅れない。曲と 2 つの音では生でも遅れ、符号化はその数倍遅れる。
  曲と並んで別の音と鳴る音は生のままにする。
- 変更したファイル：`inc/snd/xgm2.h`、`src/snd/xgm2.c`、`src/snd/xgm2/drv_xgm2.s80`、`drv_xgm2_pcm_fct.i80`、
  `drv_xgm2_pcm_mac.i80`、`drv_xgm2.s`（アセンブルした結果）
- [検証記録](releases/2026-12-09-packed-pcm.md) · [Issue #2](https://github.com/akiyan/SGDK/issues/2)

## XGM2：PCM を 64 バイト境界から鳴らす

PCM の番地の引数は「番地 ÷ 256」で、音は 256 バイト境界からしか始められなかった（符号化 PCM では 512 サンプルごと）。
PCM は 4 MB より下にしか置けない（バンクのレジスタにはビット 15〜21 だけを書く）ので、引数の上の 2 ビットは空いている。
そこに番地のビット 6〜7 を載せ、音は 64 バイト境界（符号化 PCM では 128 サンプルごと）から始められるようにした。
ループの戻り先（鳴っている間に書き換える引数）も同じ。境界は `XGM2_PCM_START_ALIGN`（64）。

- ドライバ：音を始めるとき（`handlePCMCommand`）とループで戻るとき（`updatePCM`）に、上の 2 ビットを内部の番地の
  下位バイトへ移し、上位バイトから消す。内部の番地はもともと 64 バイト刻みで進むので、それより先は変えていない。
- 曲の PCM：引数はサンプル ID の表から来て、表の番地は 4 MB より下なので、前と同じに鳴る。
- 空き：どこからも呼ばれていない `wait37_func`・`wait50_func`・`wait54_func`・`wait73_func`・`wait81_func`（23 バイト）を外した。
- 変更したファイル：`inc/snd/xgm2.h`、`src/snd/xgm2.c`、`src/snd/xgm2/drv_xgm2.s80`、`drv_xgm2_fct.i80`、
  `drv_xgm2_pcm_mac.i80`、`drv_xgm2.s`（アセンブルした結果）
- [検証記録](releases/2026-12-10-pcm-start.md) · [Issue #3](https://github.com/akiyan/SGDK/issues/3)
