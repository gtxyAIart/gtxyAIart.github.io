# gtxyAIart.github.io

用户主页仓库，唯一作用：把裸域名 `https://gtxyaiart.github.io/` 跳转到画廊
[`/gallery/`](https://gtxyaiart.github.io/gallery/)。

## 为什么需要它

GitHub Pages 的项目站只能跑在 `/<仓库名>/` 这个子路径下，`/` 根路径没有归属。
只有名为 `<用户名>.github.io` 的仓库才会占用根路径。所以这里放一个跳转页。

## 改什么

`index.html` 里只有一行需要关心：

```js
location.replace('/gallery/' + (location.search || '') + (location.hash || ''));
```

以后画廊换路径，改这一行就行。`<meta http-equiv="refresh">` 那行是给禁用 JS
的浏览器兜底用的，也要一起改。

## 不要删的东西

- `index.html` —— 唯一内容文件
- `.nojekyll` —— 阻止 GitHub 用 Jekyll 处理，纯静态页不走那套

## 部署

推到 `main` 分支即自动发布，无需其他操作。
