# button
## ボタンの種類
重要度は、Filled→Elevated→Outlinedの順

### Filled
* 「投稿する」「保存」「送信」などの主要ボタン
* フォームの一番下にある決定アクション

### Filled tonal
* セカンダリカラーを使用
* メインの補助的アクション（例: 「下書き保存」）

### Elevated
* カード内のアクション
* 背景が暗い、もしくは Flat な UIの中でボタンを目立たせたいとき

### Outlined
* キャンセルボタンや「詳細を見る」「もっと読む」「戻る」「前へ」

## ボタンサイズ
### Xsmall
```
  height: 32px;
  padding-inline: 12px;
  border-radius: 20px;
```

### small
```
height: 40px;
padding-inline: 16px;
border-radius: 20px;
```

### medium
```
height: 56px;
padding-inline: 24px;
border-radius: 28px;
```

### size: large,Xlargeは割愛

# Elevation Level
levelが上がるにつれて浮いてる感じが表現される

## level 0
App Bar (not scrolled),
Buttons (filled, tonal, outlined),
Button groups,
Cards (filled, outlined),
Carousel,
Dialog (full-screen),
Extended FAB (in navigation rail),
FAB (in navigation rail),
FAB Menu (list items),
Icon buttons,
List,
Navigation rail,
Sliderなど

## level 1
Banner,
Button (elevated),
Card (elevated),
Navigation drawer (modal)など

```
box-shadow:
  0px 1px 3px rgba(0, 0, 0, 0.2),
  0px 1px 1px rgba(0, 0, 0, 0.14),
  0px 2px 1px rgba(0, 0, 0, 0.12);
```

## level 2
App bar (scrolled),
Navigation bar,
Toolbarなど

```
box-shadow:
  0px 2px 4px rgba(0, 0, 0, 0.2),
  0px 3px 3px rgba(0, 0, 0, 0.14),
  0px 1px 5px rgba(0, 0, 0, 0.12);
```

## level3
Dialogs (modal),
Extended FAB,
FAB,
FAB Menu (close button),
Searchなど

```
box-shadow:
  0px 3px 6px rgba(0, 0, 0, 0.2),
  0px 3px 4px rgba(0, 0, 0, 0.14),
  0px 1px 8px rgba(0, 0, 0, 0.12);
```

## level 4
```
box-shadow:
  0px 4px 8px rgba(0, 0, 0, 0.2),
  0px 4px 5px rgba(0, 0, 0, 0.14),
  0px 1px 10px rgba(0, 0, 0, 0.12);
```

## level 5
```
box-shadow:
  0px 6px 10px rgba(0, 0, 0, 0.2),
  0px 5px 7px rgba(0, 0, 0, 0.14),
  0px 1px 14px rgba(0, 0, 0, 0.12);
```