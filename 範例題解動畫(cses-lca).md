[原題(Company Queries II)](https://cses.fi/problemset/task/1688)

範例動畫：

```js
// 標題
let myText = new pack_text("lca visualize", 150, 30);

// await wait(1500);
await step();

let n, m;

// 輸入測資大小
n = parseInt(input());
m = parseInt(input());

// 加入節點
myText.val = "adding nodes";
let a_node = [];
for (let i = 0; i < n; i++) {
    a_node[i] = new pack_circle({ x: 300 * Math.random() + 350, y: 300 * Math.random() + 400, });
    if (i == 0) {
        // 根節點位置固定(這裡偷用refer沒設set function就不會改變的特性)
        a_node[0].pos.x._val = new refer(function () { return 500; });
        a_node[0].pos.y._val = new refer(function () { return 100; });
    }
    a_node[i].text._val = i;
    for (let j = 0; j < i; j++) {
        // 點和點保持距離
        let t = new obj_bound(a_node[i], a_node[j], 150, Infinity);
    }
    await wait(30);
}

// 輸入每個點的祖先
let anc = [];
for (let i = 1; i < n; i++) {
    anc[i] = parseInt(input());
}

await step();
// 加入邊
myText.val = "adding edges";
let a_to = [];
let to = [];
for (let i = 0; i < n; i++) (to[i] = []), (a_to[i] = []);
for (let i = 1; i < n; i++) {
    to[anc[i]].push(i);
    let l = new pack_line(a_node[anc[i]], a_node[i], false, true);
    l.bound.k.val = 1e8;
    a_to[anc[i]].push(l);
    await wait(100);
}

// 讓節點往下墜(拉成一棵有根樹)
function gravity() {
    for (let i = 0; i < n; i++) {
        a_node[i].pos.y.val += 1;
    }
    setTimeout(() => { gravity(); }, frameT);
}

gravity();

await step();

let lift = [];
let a_lift = [];
let depth = new Array(n);
for (let i = 0; i < n; i++) lift[i] = [];

// lca 初始化
async function initDfs(me = 0, d = 0) {
    a_node[me].mark._val = true;
    depth[me] = d;

    await wait();
    // await wait(500);

    a_lift[me] = new pack_array(a_node[me].pos);
    if (me != 0) {
        // 若此節點不是跟節點->有祖先->加到table裡
        a_lift[me][0] = lift[me][0];
        a_lift[me].boxArray[0].mark.val = true;
        a_node[lift[me][0]].mark.val = true;
        await step();
        // await wait(500);
        a_lift[me].boxArray[0].mark.val = false;
        a_node[lift[me][0]].mark.val = false;
    }
    for (let i = 1; Math.pow(2, i) <= depth[me]; i++) {
        // 初始化節點"躍遷"(好中二awa), 並以動畫呈現"跳2^(i-1)步到a節點，再跳2^(i-1)步到b節點，得出跳2^i步會到b節點"的概念
        lift[me][i] = lift[lift[me][i - 1]][i - 1];

        a_lift[lift[me][i - 1]].hide.val = false;
        await step();
        // await wait(500);

        a_lift[me].boxArray[i - 1].mark.val = true;
        a_node[lift[lift[me][i - 1]][i - 1]].mark.val = true;
        a_lift[lift[me][i - 1]].boxArray[i - 1].mark.val = true;
        await step();
        // await wait(500);
        a_lift[me][i] = lift[lift[me][i - 1]][i - 1];
        a_lift[me].boxArray[i].mark.val = true;
        await step();
        // await wait(500);

        a_lift[me].boxArray[i].mark.val = false;
        a_lift[me].boxArray[i - 1].mark.val = false;
        a_lift[lift[me][i - 1]].boxArray[i - 1].mark.val = false;
        a_node[lift[lift[me][i - 1]][i - 1]].mark.val = false;
        a_lift[lift[me][i - 1]].hide.val = true;
        await step();
        // await wait(500);
    }

    a_lift[me].hide.val = true;
    await step();
    // await wait(500);

    // 如果節點躍遷初始化完成，lift table會隱藏(讓畫面更乾淨)，可以右鍵點開，且滑鼠移動到lift table的某格時，會標記他與相對應的躍遷位置
    a_node[me].addEventListener("contextmenu", function (event) { event.preventDefault(); this.hide.val ^= true; }.bind(a_lift[me]));
    for (let i = 0; i < lift[me].length; i++) {
        a_lift[me].boxArray[i].addEventListener("mouseover", function () { a_lift[me].boxArray[i].mark.val = true; a_node[lift[me][i]].mark.val = true; });
        a_lift[me].boxArray[i].addEventListener("mouseout", function () { a_lift[me].boxArray[i].mark.val = false; a_node[lift[me][i]].mark.val = false; });
    }

    a_node[me].mark._val = false;
    for (let i = 0; i < to[me].length; i++) {
        lift[to[me][i]][0] = me;
        a_to[me][i].mark._val = true;
        await step();
        // await wait(500);
        await initDfs(to[me][i], d + 1);
        a_to[me][i].mark._val = false;
    }

    await step();
    // await wait(500);
}


myText.val = "init table"
await initDfs();

await step();

// 解答lca
async function lca(a, b) {
    myText.val = `get lca(${a}, ${b})`;
    if (depth[a] < depth[b]) {
        let k = a;
        a = b;
        b = k;
    }

    a_node[a].mark._val = true;
    a_node[b].mark._val = true;

    await step();
    // await wait(500);

    // 以動畫呈現"求lca時，兩節點以二的冪次上升"的過程
    myText.val = "lift to same depth";
    if (depth[a] != depth[b]) {
        let diff = depth[a] - depth[b];
        for (let i = parseInt(Math.log2(diff)); i >= 0; i--) {
            if (Math.pow(2, i) > depth[a]) {
                continue;
            }
            let a_a = a;
            a_lift[a_a].hide.val = false;
            a_lift[a_a].boxArray[i].mark.val = true;
            if (Math.pow(2, i) <= diff) {
                await step();
                // await wait(500);
                a_node[a].mark._val = false;
                a = lift[a][i];
                a_node[a].mark._val = true;
                diff -= Math.pow(2, i);
            }
            await step();
            // await wait(500);
            a_lift[a_a].hide.val = true;
            a_lift[a_a].boxArray[i].mark.val = false;
        }
    }

    if (a == b) {
        a_node[a].mark._val = false;
        return a;
    }

    myText.val = "binary search";
    for (let i = parseInt(Math.log2(depth[a])); i >= 0; i--) {
        if (Math.pow(2, i) > depth[a]) continue;
        let a_a = a, a_b = b;
        a_lift[a_a].boxArray[i].mark.val = true;
        a_lift[a_b].boxArray[i].mark.val = true;
        a_lift[a_a].hide.val = false;
        a_lift[a_b].hide.val = false;
        if (lift[a][i] != lift[b][i]) {
            await step();
            // await wait(500);
            a_node[a].mark._val = false;
            a_node[b].mark._val = false;
            a = lift[a][i];
            b = lift[b][i];
            a_node[a].mark._val = true;
            a_node[b].mark._val = true;
        }
        await step();
        // await wait(500);
        a_lift[a_a].boxArray[i].mark.val = false;
        a_lift[a_b].boxArray[i].mark.val = false;
        a_lift[a_a].hide.val = true;
        a_lift[a_b].hide.val = true;
    }
    await step();
    // await wait(500);
    a_node[a].mark._val = false;
    a_node[b].mark._val = false;

    myText.val = `ans is ${lift[a][0]}`;
    a_node[lift[a][0]].mark._val = true;
    await step();
    // await wait(1000);
    a_node[lift[a][0]].mark._val = false;

    return lift[a][0];
}

myText.val = "getting answer";

for (let i = 0; i < m; i++) {
    let a, b;
    a = parseInt(input());
    b = parseInt(input());
    print(await lca(a, b));
    print("\n");
    await step();
    // await wait(1000);
}

/*
input: 

10 5
0 0 1 1 2 3 3 4 8
1 2
4 5
3 8
4 9
6 9

expected output:

0
0
1
4
1
*/



/*
input: 

10 10
0 1 2 1 4 2 1 1 3
5 0
0 2
0 8
8 5
4 7
3 2
9 7
9 4
3 3
5 0


expected output:

0
0
0
1
1
2
1
1
3
0
*/

```