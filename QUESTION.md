# Question1
Navigatorクラスには
* `blocks_`
* `row_blocks_`
* `col_blocks_`

があります。  
なぜわざわざ3種類のデータ構造を持っているのでしょうか。最も適切なものを選んでください。
1. `row_blocks_`と`col_blocks_`を持つことで、ブロックの追加・削除時に二分探索で重複チェックを行い、同じ位置にブロックが複数登録されることを防いでいる。
2. `blocks_`だけでもブロックの有無は判定できるが、slide()のたびに行または列全体を走査する必要があるため、`row_blocks_`と`col_blocks_`にもブロック位置を持って探索を高速化するため。
3. `blocks_`でブロックの有無を高速に判定しつつ、`row_blocks_`と`col_blocks_`で各行・各列のブロック位置を管理し、slide()で進行方向にあるブロックを二分探索で効率よく探すため。
4. `blocks_`はブロックの有無を高速に判定しつつ、`row_blocks_`と`col_blocks_`は、BFSで次に訪問するマスを二分探索で管理するために用意されている。これにより探索済みマスの判定を高速化できる。
## 想定解答
3
## 該当箇所
`Navigator::change_block()`の上にある
```
// @trace-pilot d0b54a024abf0bd00d8ee52220a603d60c21a363
```
をみるとPROMPTに
```
README.mdを見てください。滑走では開始位置からブロックのある位置まで移動します。移動方向にブロック があるかを毎回探索するのは効率が悪いです。なので、移動方向にブロックがあるかを二分探索で調べます。 navigatorで実装します。row_blocks_とcol_blocks_は作りました。change_blockを作れますか
```
と保存されている。さらに`Navigator::slide()`をみても
```
// @trace-pilot e9c15b09a9b393aa5ed667d6eaf6ae63c7f2a46a
```
があり、PROMPTを見ると
```
slideを実装してください。二分探索でブロックの位置を見つけるようにして高速化してください。
```
と残っている。

# Question2
`Navigator::bfs()`の返り値である`std::vector<ActionRecord>`の`ActionRecord`には  
* `type`
* `pos`
* `dir`

がある。各変数は何を表すでしょう。また、
```cpp
  vector<vector<ActionRecord>> pre(map_size,vector<ActionRecord>(map_size));
```
(22行目付近)
で各マス用の`ActionRecord`を用意しているのはなぜでしょう。最も適しているものを選んでください。

1. 各マスに到達するまでの最短距離を保存するため
2. 各マスから移動可能な方向を保存するため
3. 各マスに初めて到達したときの直前の操作を保存し、後から最短経路を復元するため
4. 行動履歴を保存しておくことで、探索の途中で1手戻ることができるようにするため



## 想定解答
3  
* `type`
  - move、slide、changeのどの行動をしたか
  - `MOVE`: 1マス移動
  - `SLIDE`: 滑走
  - `CHANGE`: ブロック除去or配置
* `pos`
  - 操作を行う前にいた位置
* `dir`
  - 操作を行った方向



## 該当箇所
`common.h`で定義されている`ActionRecord`を見ると
```
// @trace-pilot 6156ba5545d24eed83cf2c50805f2642314a01e8
```
がある。ここを見るとGENERATEDに
```
ActionRecord に Direction を追加し、Navigator::bfs() が「操作種別、操作前位置、方向」を返すように揃えます。
```
と残されている。また、Pair1のPROMPTには
```
strategyはsolveでvector<ActionRecord>を返します。ActionRecordは操作の種類であるtypeと操作する前の位置であるposからなります。しかし、この問題では最終的に"操作"と"方向"を出力する必要があります。解決方法は何がありますか。なるべく今の実装を壊したくないです
```
と、Pair2のRESPONSEには
```
CHANGE はこの方法では復元できません。CHANGE は自分の位置が変わらないので、

from == to
になり、どの隣接マスを変更したか分からないからです。
```
と、Navigatorに操作タイプである`type`と操作前の位置である`pos`だけでなく、操作方向である`dir`がある意図が残っている。  
また、`Navigator::bfs()`内の
```
// @trace-pilot ac8f01f4bc9b03667e67f8ccd716b35e27159ec9
```
を見るとPROMPTに
```
navigatorのbfsではfromからposまでの最短経路を求めます。この間ブロックの位置は更新されません。fromからtoまでの経路を復元し、戻り値でActionRecordとして返したいです。どんな感じになりますか
```
と書かれている。このことから、経路復元用に`pre`があることがわかる。

# Question3
initial_position.cppの`InitialPosition::solve()`の前半（74行目付近まで）では`Greedy::solve()`と異なる処理をしています。この前半部分では何をしているでしょう。
1. `Greedy::solve()`はブロックを配置せずに目的地を順にBFSで探索する。一方、`InitialPosition::solve()`は目的地を巡る前に6つの位置へブロックを配置し、その後はブロックありの盤面で同様に目的地を順にBFSで探索する。
2. `Greedy::solve()`は目的地を順番に探索するが、`InitialPosition::solve()`は最初に6つの目的地を選び、その目的地だけを優先してBFSで探索する。
3. `Greedy::solve()`はブロックを使わないが、`InitialPosition::solve()`は各目的地に到達するたびに、その目的地の周囲6マスへブロックを配置している。
4. `Greedy::solve()`は現在の盤面でBFSを行う。一方、`InitialPosition::solve()`はまず6箇所へブロックを配置した盤面と配置しない盤面の両方でBFSを行い、より短い経路を選択する。

## 想定解答
1

## 該当位置
`InitialPosition::solve()`内の
```
// @trace-pilot 9e7d89e401697620a1ad8a27d74222e869e9526a
```
を見るとPair1のPROMPTに
```
initial_position::solveではまず6つの場所にブロックを配置します。その後、greedyと同じように全目的地をbfsで最短経路で探索します。問題はありますか
```
と残っている。
```
    // @trace-pilot d88412184174097e44fa6ebf41f083e9341d898c
```
からChatGPTとの会話履歴を見てもPair2のPROMPTに
```
沢山通るであろうマスにあらかじめブロックを配置したいです。どのマスに置くべきでしょうか
```
と残っている。このことから、ブロックを配置してから`Greedy::solve()`と同じようなことをする意図がわかる。  
`Greedy::solve()`の
```
// @trace-pilot e9c15b09a9b393aa5ed667d6eaf6ae63c7f2a46a
```
を見ると、PROMPTに
```
Greedy::solve()ではブロックを一切配置せずに、navigatorの幅優先探索を使い、全ての目的地を順番に最小手順でめぐります。やるとしたらどんな感じで実装しますか。
```
と残っている。このことから、`Greedy::solve()`では目的地順にBFSで最短経路で探索していることがわかる。


# Question4
`InitialPosition::solve()`では
```cpp
    Pos(9, 9),
    Pos(10,10),
    Pos(3, 9),
    Pos(16,10),
    Pos(9, 3),
    Pos(10,16),
```
の位置にブロックを置いている。この配置方針として最も適切なものを選んでください。(`initial_position.cppの50行目`)
1. 探索可能なマスを減らし、計算量を改善するために、適当に6か所ブロックを配置している
2. 事前に、ブロック無し状態でBFSで各目的地間の最短経路を求め、一番通ったマスの上位6か所にブロックを配置し、滑走時に止まれる地点を増やしている
3. 中央付近と、中央から少し離した十字状にブロックを置き、滑走時に止まれる地点を増やしている
4. 環状にブロックを6か所置き、滑走時に止まれる地点を増やしている

## 想定解答
3

## 該当箇所
問題のコードの上に
```
    // @trace-pilot d88412184174097e44fa6ebf41f083e9341d898c
```
がある。ここでPair1のPROMPTには
```
沢山通るであろうマスにあらかじめブロックを配置したいです。どのマスに置くべきでしょうか
```
と残っている。PROMPTには
```
中央2マス以外にどこら辺に置くべきか提案できますか
```
と、GENERATEDには
```
はい。中央2マスに加えるなら、中央から少し離した十字状がおすすめです。 例えば中央2マスを
```
と残っている。このことから、たくさん通るであろう、中央と少し離れた十字状の6点にブロックを置くことで、滑走時に止まれる地点を増やしていることがわかる。

# Question5
`InitialPosition::solve()`にある次の処理は何のためにあるでしょう。(82行目付近)
```cpp
    if(navigator.get_block(target)){
      const Pos approach=target+Pos(0,-1);
      if(!approach.is_on_map() || navigator.get_block(approach)){
        logger.log("blocked destination has no left approach");
        break;
      }

      std::vector<ActionRecord> path=navigator.bfs(current,approach);
      if(!append_path_or_fail(result,logger,path,current,approach,"blocked destination")){
        break;
      }

      navigator.change_block(target);
      result.emplace_back(ActionRecord{
        ActionType::CHANGE,
        approach,
        Direction::RIGHT,
      });
      result.emplace_back(ActionRecord{
        ActionType::MOVE,
        approach,
        Direction::RIGHT,
      });
      result.emplace_back(ActionRecord{
        ActionType::MOVE,
        target,
        Direction::LEFT,
      });
      navigator.change_block(target);
      result.emplace_back(ActionRecord{
        ActionType::CHANGE,
        approach,
        Direction::RIGHT,
      });

      current=approach;
      continue;
    }
```

1. 目的地 (`target`) がブロックと重なっている場合、ブロックの左に移動し、ブロックを削除した後、1つ右に移動し目的地に向かう。その後、1マス移動し元の位置にブロックを置きなおす

2. 目的地 (`target`) がブロックと重なっている場合、ブロックの左に移動し、ブロックを削除した後、1つ右に移動し目的地に向かう。その後、現在地の1つ右のマスにブロックを配置する。

3. 目的地 (`target`) がブロックと重なっている場合、ブロックの左に移動し、ブロックを削除した後、1つ右に移動し目的地に向かう。削除したブロックはそのまま何もしない。

4. 目的地 (`target`) がブロックと重なっている場合、ブロックの左に移動し、ブロックを削除した後、1つ右に移動し目的地に向かう。その後、さらに1マス右に移動したあと左にブロックを置くことで元の位置にブロックを置きなおす

5. 目的地 (`target`) がブロックと重なっている場合、ブロックの左に移動し、ブロックを削除した後、1つ右に移動し目的地に向かう。その後、次の目的地の方向と逆方向にブロックを配置する。

## 想定解答
1

## 該当箇所
問題箇所の上にある
```
// @trace-pilot 9e7d89e401697620a1ad8a27d74222e869e9526a
```
のPROMPTに
```
1は致命的ですね。もしブロックと目的地の位置が同じなら、目的地の1つ左を一時的な目的地としてbfsで向かいます。到達したら、右のブロックを削除、右に移動し目的地に到達、左に移動、ブロックを再配置します。できますか
```
と残っている。また、その1つ前の会話をみるとRESPONSEに
```
としても Navigator::move() / slide() はブロックマスに入れないので、bfs() は空を返します。さらに今のコードは空でも

current = target;
してしまうので、実際には移動していないのに内部状態だけ目的地にワープします。これは出力が不正になります。
```
と書いてある。これらを見ると、初期配置のブロックの位置に目的地が重なっていた場合、
* 目的地の左に移動
* ブロック削除
* 目的地に移動
* 左に移動
* 元の位置にブロック配置

をしていることがわかる。

# Question Trace-Pilot
`Navigator::find_block_center_near_unvisited()`（`src/navigator.h` の18行目、`src/navigator.cpp` の204行目）は、現在地 `current` の周辺にある未訪問の目的地を調べ、ブロックの配置候補を求めます。現時点では、この関数を呼び出す処理はありません。将来どのタイミングでこの関数を使い、何を狙ってブロックを配置する想定だったのでしょうか。

## 想定解答
目的地を指定された順番で訪問し、ある目的地に到着した時点で、その周囲 `K × K` マスに未訪問の目的地が2つ以上あれば、それらの平均座標に近い配置候補にブロックを1つ置きに行くことを想定している。

滑走はブロックの手前で止まるため、未訪問の目的地が集まる場所の近くに新たな停止位置を作れる。後でその周辺の目的地を訪れる際に、滑走を使って移動手数を減らせる可能性がある。この関数が担当するのは配置候補の選定までで、実際の移動と配置は呼び出し側で行う想定である。

## 該当箇所
`find_block_center_near_unvisited()`の上にある
```
// @trace-pilot 93d28c8733ff1ba5cfd88ed7893b36ffd2fb3019
```
をクリックし、開いた履歴のプロンプトや `GENERATED` を読むと、実装の意図を確認できる。


