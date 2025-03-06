```js
let displayText1 = new pack_text("cses Longest Flight visualizing", 150, 25);

await step();

var n = parseInt(input());
var m = parseInt(input());

displayText1._val = "init vertices";

{// init array
    var a_v = [];
    var to = [];
    var a_to = [];
    var best_to = [];
    var best_length = [];
    for (let i = 1; i <= n; i++) {
        to[i] = [];
        a_to[i] = [];
        best_length[i] = -1;
        best_to[i] = -1;
    }
}

{// add vertices
    for (let i = 1; i <= n; i++) {
        a_v[i] = new pack_circle(new Coordinate2d(300 + 200 * (2 * Math.random() - 1), 400 + 200 * (2 * Math.random() - 1)));
        a_v[i].text.val = i;
        a_v[i].fill._val = new refer(function () { if (best_length[i] == -1) { return "aqua"; } else { return "white"; } });
        a_v[i].stroke._val = new refer(function () { if (best_length[i] == -1) { return "aqua"; } else { return "red"; } });
        let t = new pack_text(new refer(function () { return best_length[i]; }), new refer(function () { return a_v[i].pos.x + 30 }), a_v[i].pos.y)
        for (let j = 1; j < i; j++) {
            let t = new obj_bound(a_v[i], a_v[j], 150, Infinity);
        }
        // await wait(50);
    }

}

await step();

displayText1._val = "init edges";

{// add edges
    for (let i = 1; i <= m; i++) {
        let a = parseInt(input());
        let b = parseInt(input());
        to[a].push(b);
        let l = new pack_line(a_v[a], a_v[b], false, true);
        Reflect.defineProperty(l, "start", { value: a });
        Reflect.defineProperty(l, "end", { value: b });
        l.mark._val = new refer(function () { if (best_to[this.start] == this.end) { return true; } else { return false; } }.bind(l));
        l.stroke._val = "aliceblue";
        a_to[a].push(l);
        // await wait(50);
    }
}


await step();
displayText1._val = "dfs & dp";



{// dfs from 0
    async function dfs(me) {
        a_v[me].mark.val = true;
        best_length[me] = -2;
        await step();
        if (me == n) {
            best_length[me] = 1;
            await step();
        } else {
            for (let j in to[me]) {
                let i = to[me][j];
                if (best_length[i] == -1) {
                    a_to[me][j].stroke._val = "black";
                    await dfs(i);
                    await step();
                    a_to[me][j].stroke._val = "aliceblue";
                }
                if (best_length[i] == -2) {
                    continue;
                }
                if (best_length[i] + 1 > best_length[me]) {
                    best_length[me] = best_length[i] + 1;
                    best_to[me] = i;
                    await step();
                }
            }
        }
        a_v[me].mark.val = false;
        return;
    }


    await dfs(1);
}

displayText1._val = "printing ans";

{// print ans
    if (best_length[1] == -1) {
        print("IMPOSSIBLE");
    } else {
        print(best_length[1]);
        print('\n');
        let me = 1;
        do {
            await step();
            print(me);
            print(' ');
            a_v[me].fill._val = "red";
            me = best_to[me];
        } while (me != -1);
    }
}





/*
5 5
1 2
2 5
1 3
3 4
4 5


*/

/*
10 10
8 4
2 10
1 3
4 9
1 8
5 6
8 7
7 2
9 10
5 3


*/

/*
9 10
1 2
2 3
1 4
3 4
4 5
4 9
9 5
3 7
7 8
8 6


*/
```