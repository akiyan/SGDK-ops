# SGDK-ops

`Stephane-D/SGDK` を直接フォークした `akiyan/SGDK` の変更情報、導入手順、検証記録を管理する。
実装と試験、機能や不具合の Issue は本体に置く。 [SGDK 本体](https://github.com/akiyan/SGDK/tree/akiyan) · [Issue](https://github.com/akiyan/SGDK/issues)

既定ブランチの `akiyan` は、固定した上流コミットを基準に独自の変更を加えている。
初回は SGDK 2.11 を基準に、**他のツールが書いた XGM ファイルのループ点が失われる**不具合を直した。
[変更情報](sgdk_akiyan_fork.md) · [Issue #1](https://github.com/akiyan/SGDK/issues/1) · [Issue #2](https://github.com/akiyan/SGDK/issues/2) · [Issue #3](https://github.com/akiyan/SGDK/issues/3) · [上流 2.11](https://github.com/Stephane-D/SGDK/releases/tag/v2.11)

AI の自動操作や高速な反復の効率がよくなる変更、および他のツールとつなぐときに必要な修正を、特定のタイトルに
依存しない汎用の形で加える。

- [導入と試験](docs/setup.md)
- [XGM Player に XGM2 の曲を追加する](docs/setup.md#xgm-player-に-xgm2-の曲を追加する)
- [XGM2 の PCM を 64 バイト境界から鳴らす変更の検証記録](releases/2026-12-10-pcm-start.md)
- [XGM2 の符号化 PCM（1 バイトで 2 サンプル）の検証記録](releases/2026-12-09-packed-pcm.md)
- [XGM Player の XGM2 対応の検証記録](releases/2026-12-09.md)
- [最初の修正の検証記録](releases/2026-11-27.md)

ここに置く文書は MIT ライセンス。本体のライセンスは上流（MIT）に従う。 [文書のライセンス](LICENSE)
