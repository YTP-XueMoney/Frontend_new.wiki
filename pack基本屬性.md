以下屬性大多適用於pack_circle, pack_square, pack_text, pack_line等

`Coordinate2d pos` 此物件的位置

`layer` 此物件的圖層(越高表示越上面)

`pointer hide` 此物件的隱藏與否

`svgObj` 此物件的svg物件

`pointer hide` 此物件的隱藏與否

`pointer fill & pointer stroke` 此物件的svg物件的fill和stroke屬性

`layer` 此物件的圖層(越高表示越上面)

`pointer mark` 此物件是否有被標記

`pointer markFill & pointer markStroke` 被mark時，此物件的svg物件的fill和stroke屬性

`delete()` 刪除此物件

`addAttribute(att, value)` 對svg物件新增屬性(如果value是pointer，則屬性的數值會是動態的)

可直接對這些物件進行其他svg相關操作(如addEventListener)，操作會導向原始svg物件

<details>
<summary>範例程式</summary>

```
// 一個 鼠標移動到上面就會被mark 的圓
let c = new pack_circle({ x: 200, y: 50 })
c.addEventListener("mouseover", function () { c.mark._val = true; })
c.addEventListener("mouseout", function () { c.mark._val = false; })
//

// 一個 被點擊就會隨機變色 的方形
let s = new pack_square(200, 100);
s.addEventListener("click", function () {
    var colors = ['#ff0000', '#00ff00', '#0000ff'];
    var random_color = colors[Math.floor(Math.random() * colors.length)];
    s.fill._val = random_color;
    var random_color = colors[Math.floor(Math.random() * colors.length)];
    s.stroke._val = random_color;
})
//


```

</details>