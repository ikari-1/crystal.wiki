## CSSの種類について
- クラス名、プロパティの衝突を防ぐために「 CSS Modules 」を採用します。


## クラス名の命名規則
- キャメルケースでの記述を採用します。（例：hogeButton）


## CSSプロパティの記述順
- 可読性とメンテナンス性を向上させるためにCSSプロパティを意味ごとにグループ分けし、以下の順番を参考にし記述することを推奨します。


### 1. レイアウト関係
- 要素の表示や配置に関するもの。

`display, flex-direction, text-align, align-items, justify-content, grid, gap, position, top, left など`


### 2. ボックスモデル関係
- 要素のサイズや余白に関するもの。

`width, height, margin, padding, border, border-radius, box-sizing など`


### 3. フォント関係
- 文字サイズや色、テキストの装飾に関するもの。

`font-size, color, text-align, text-decoration など`


### 4. 背景、装飾関係
- 背景やボックスの装飾に関するもの。

`background, box-shadow, opacity など`


### 5. アニメーション、その他
- アニメーション関係やその他のもの。

`animation, transition, cursor など`


### 記述例
以下に例を記載しますが、実際に書く際コメントは不要です。
```
.example {
  /* レイアウト関係 */
  display: flex;
  text-align: center;
  justify-content: center;

  /* ボックスモデル関係 */
  max-width: 300px;
  width: 100%;
  height: 30px;
  margin: 20px;
  padding: 20px;

  /* フォント関係 */
  font-size: 10px;
  color: black;

  /* 背景、装飾関係 */
  background-color: gray;

  /* アニメーション、その他 */
  cursor: pointer;
}
```