# 紹介

IO_MFi は、MFi (NTT ドコモの i モードの着信メロディ、拡張子 .mld) を読む PHP ライブラリです。
ファイルヘッダ部、データインフォメーション部、トラック部のイベント列を配列に読み込み (parse)、ダンプし (dump)、配列からバイナリに書き戻し (build) ます。初期の試作です。
バイト単位の読み書きに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

PHP 5.6 以降と IO_Bit (`^4.0`) が必要です。

```
% composer require yoya/io_mfi
```

composer を使わない場合は、IO_MFi と IO_Bit の `IO` を PHP の include_path に置きます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_MFi.git
% cp -r IO_Bit/IO IO_MFi/IO <PHP_INCLUDE_DIR>/.
```

`IO/MFi.php` は、カレントディレクトリに `vendor/autoload.php` があればそれを読み、無ければ include_path から `IO/Bit.php` を読みます。

## できること

- ファイルヘッダ部 (`melo`) を読み、ファイル長を確かめる
- データインフォメーション部 (`titl`, `sorc`, `vers`, `date`, `copy`, `prot`, `note`, `exst`。知らない識別子は中身をそのまま持つ)
- トラック部 (`trac`) のイベント: ノートメッセージ (ボイス・音程・音の長さ。MFi2 の音の強さとオクターブシフト) と拡張ステータス
- 構造のダンプ (音程の音名つき)。`-h` で要素ごとのバイト列の 16 進ダンプも
- 配列を書き換えてバイナリに書き戻す (build)。長さとオフセットは計算し直し、変更しなければ元のファイルとバイト単位で一致

## できないこと

- 拡張ステータスの中身 (テンポ、音色、音色編集など) の解釈
- イベントの時刻や音程を扱いやすい形に変換すること (配列の値をそのまま書き換えます)

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_MFi/wiki/Design) | クラスの構成、配列のキー、parse と build の流れ、エラー時の挙動、既知の制限 |
| [利用方](https://github.com/yoya/IO_MFi/wiki/Usage) | 読む・ノートを並べる・書き換えて書き出す・ダンプするコード例と、`sample/mfidump.php`、`sample/mfirebuild.php` の使い方 |
| [機能](https://github.com/yoya/IO_MFi/wiki/API) | プロパティとメソッドの一覧 |
| [MFi 形式](https://github.com/yoya/IO_MFi/wiki/Format) | MFi の構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_MIDI](https://github.com/yoya/IO_MIDI/wiki) | 同じく演奏データを持つ、標準 MIDI ファイルの形式 |
| [IO_SMAF](https://github.com/yoya/IO_SMAF/wiki) | 同じく携帯電話の着信メロディに使われた形式 |

ほかの音声の形式: [IO_SoundFont](https://github.com/yoya/IO_SoundFont/wiki), [IO_WAV](https://github.com/yoya/IO_WAV/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php -d include_path=.:../IO_Bit tests/run.php
```

IO_Bit は `vendor/` (composer install した場合) か include_path から読みます。失敗すると終了コード 1 を返します。
