```ts
// エラーになる
let myName: Stirng = null;
// エラーにならない
let myName2: String | null = null;
```

```ts
// 型推論 リスト5
let myName = "YamadaTaro";
console.log(`私の名前は${myName.length}文字です`)
// -> [LOG]: "私の名前は10文字です" 
```

```ts
// any型 リスト7
let myName: any = null;
console.log(`私の名前は${myName.length}文字です`);
// -> 静的検査は通りが実行時にエラーになる
```

```ts
// プリミティブと対応するリテラル リスト9
const val1: null = null;
const var2: undefined = undefined;
const var3: boolean = true;
const var4: number = 12345;
// const var5: bigint = 12345678901234567890n; // ES2020以前だとエラーになる
const var6: string = "TaroYamada";
const var7: symbol = Symbol("foo");
```

```ts
// 配列型 リスト10
const numbers: number[] = [1, 2, 3];

// オブジェクトリテラル リスト11
const user: { name: String; age: number} = { name: "YamadaTaro", age: 35 };

// 関数に型注釈 リスト12
const isEven1 = (num: number): boolean => num % 2 === 0; // isEven1自体に(Scalaのように)型注釈はつけられないのだろうか
function isEven2(num: number): boolean {
    return num % 2 === 0;
}
// 関数型の肩注釈
const isEven3: (num: number) => boolean = (num: number): boolean => num % 2 === 0;
```

```ts
// Union型 リスト14
const middleName: string | null = prompt('ミドルネームを入力してください。無い場合はキャンセルしてください。');
// console.log(`あなたのミドルネームは${middleName.length}文字です`);
if (middleName !== null) {
    console.log(`あなたのミドルネームは${middleName.length}文字です`); // これはチェックが入っているのでエラーにならない
}
```

```ts
// オブジェクトの型名表現には `object` も使える 1-2-リスト6
const myObject: object = {name: "田中", age: 24};
const myArray: object = [1, 2, 3];
const muFunc: object = () => {
    console.log("hello, world!");
}
```

```ts
// 文字列または数値の要素で構成される配列 1-2.リスト13
const dataList: (string | number)[] = ["田中", "鈴木", 24];

// 配列でタプル型を実現 1-2.リスト14
const datalist2: [string, string, number] = ["田中", "鈴木", 24];
// const datalist3: [string, string, number] = ["田中", "鈴木", "24"]; // コンパイルエラー

```


