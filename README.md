# 8queentest

A Java Swing exercise in solving the eight queens puzzle by hand. Place eight queens on an 8 × 8 board without sharing a row, column or diagonal.

Java Swing で作った、手動で解く8クイーン問題の学習記録です。8 × 8 の盤面で、縦・横・斜めに重ならないように8個のクイーンを置きます。

![A queen in column four, row four blocks 27 squares and leaves 36 open](queen-flow.svg)

*Illustrated first move, counting from the top left / 左上から数えて4列目・4行目に置いた例です。*

## Run from source / ソースから起動

Use a JDK and a graphical desktop. From the repository root, compile [EightQueenManWithBanpei.java](EightQueenManWithBanpei.java) into a fresh directory and run only that output.

JDK とデスクトップ環境が必要です。リポジトリ直下で新しい出力先にコンパイルし、そこに生成したクラスだけを実行します。

```sh
mkdir demo-classes
javac -encoding UTF-8 -d demo-classes EightQueenManWithBanpei.java
java -cp demo-classes EightQueenManWithBanpei
```

## Try the first move / 最初の1手

1. Click an open square. A yellow **Q** marks the queen. 空きマスをクリックすると黄色の **Q** が表示されます。
2. Red squares are blocked. In the example, the queen attacks 14 squares along its row and column and 13 diagonally. 赤いマスには置けません。図では縦横に14マス、斜めに13マスがふさがり、空きは36マスです。
3. Keep placing queens until no open squares remain. The label reports success at eight or shows how many you placed. 空きがなくなると、8個なら正解、途中で行き詰まれば置けた個数が表示されます。

**New** resets the entire board. There is no undo or automatic solver. **New** で最初からやり直します。1手戻す機能や自動探索はありません。

### Why a 10 × 10 array? / 番兵の役割

The playable board occupies indices 1 through 8. A border of `STATE_BANPEI` cells stops each of the eight directional scans.

配列の添字1〜8を盤面として使い、外周の0と9に番兵を置きます。クイーンから8方向に進む処理は、番兵に出会うと止まります。

## Verification / 確認範囲

The diagram follows the source logic. Compilation and Swing behavior on current JDKs remain unverified.

図はソースの処理をもとに作成しました。現行 JDK でのコンパイルと Swing 画面の動作は未確認です。
