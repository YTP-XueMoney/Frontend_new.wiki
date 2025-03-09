`new pack_text(text = "text", x = 120, y = 120)`

property - `pointer text`

顯示的字

property - `val`

指向 property `text` 的內容

特殊用法：如果文字內容為數字，可以直接做數學運算

<details>
<summary>範例程式</summary>

```js
let t = new pack_text("123");
let a = new pack_text("456");
print(t * a);
```

</details>