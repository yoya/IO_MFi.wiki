[[Home]] > [[機能|API]]

# 機能

プロパティとメソッドの一覧です。配列のキーは [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## IO_MFi

| メソッド | 内容 |
|---|---|
| `parse($mfidata)` | MFi のデータを読み、プロパティに入れる。識別子が `melo` でない、ファイル長が合わない、`OffsetToTrack` が 3 より小さいときは `Exception`、データが途中で切れているときは `IO_Bit_Exception` |
| `dump($opts = array())` | プロパティの中身を表示する。ファイルヘッダのデータタイプの名前と、ノートメッセージのボイス・音程・音の長さ (MFi2 では音の強さとオクターブシフトも) を添える。`$opts['hexdump']` が真なら、ファイルヘッダ、データインフォメーションの各エントリ、各トラックのヘッダ (8 バイト)、各イベントの後に、元の入力のバイト列の 16 進ダンプを出す |
| `build($opts = array())` | プロパティからバイナリを作り、文字列で返す (表示はしない)。計算し直すもの、元のまま書くもの、例外は下の「build」 |

| プロパティ | 内容 |
|---|---|
| `headers` | ファイルヘッダ部 ([設計](https://github.com/yoya/IO_MFi/wiki/Design) の「データの持ち方」) |
| `datainfos` | データインフォメーション部の配列 |
| `tracks` | トラック部の配列 |
| `noteTable` | 音程の値 (0〜63) → 音名 (`A`, `A+`, `B`, `C`, ... , `n/a`) の表 |

`parse()` は、`-h` と build の為に入力の配置を `_bitio`, `_datainfoRanges`, `_trackRanges`, `_eventRanges`, `_datainfoRest`, `_trackRest`, `_trailing` に覚えます。内部用で、上の配列の形は変わりません。

## build

- 計算し直す: `FileLength`、`OffsetToTrack`、トラックの `Length`、拡張ステータス 0xF0, 0xF1, 0xFF の `Length`、可変長のデータインフォメーション (`titl` など、知らない識別子も) の `Length`
- 読んだ値のまま書く: `NumberOfTrack`、決まった長さの識別子 (`sorc`, `note`, `exst`, `vers`) の `Length` (`Data` は決まった長さで書く)
- 入力のまま書き戻す: parse が読み飛ばしたバイト (最後のデータインフォメーションの後の 6 バイト未満、トラックの最後のイベントの後の 3 バイト未満、最後のトラックの後の 8 バイト未満)
- ノートイベントの `Data2` は、データインフォメーションの `note` が 1 のときだけ書く
- `Exception` を投げる: `note` と `Data2` の有無が食い違う、値がフィールドに入らない (範囲外や整数でない)、識別子が 4 バイトでない

## サンプル

| スクリプト | 内容 |
|---|---|
| `sample/mfidump.php [-f] <file> [-h]` | `dump()` を呼ぶ。`-f -` で標準入力、`-h` で 16 進ダンプ |
| `sample/mfirebuild.php -f <file>` | parse して `build()` した結果を標準出力に出す。読めないときはメッセージを STDERR に出し終了コード 1 |
