```ts
// エラーになる
let myName: Stirng = null;
// エラーにならない
let myName2: String | null = null;
```

```
// 型推論 リスト5
let myName = "YamadaTaro";
console.log(`私の名前は${myName.length}文字です`)
// -> [LOG]: "私の名前は10文字です" 
```

```
// any型 リスト7
let myName: any = null;
console.log(`私の名前は${myName.length}文字です`);
// -> 静的検査は通りが実行時にエラーになる
```

```
// プリミティブと対応するリテラル リスト9
const val1: null = null;
const var2: undefined = undefined;
const var3: boolean = true;
const var4: number = 12345;
// const var5: bigint = 12345678901234567890n; // ES2020以前だとエラーになる
const var6: string = "TaroYamada";
const var7: symbol = Symbol("foo");
```
