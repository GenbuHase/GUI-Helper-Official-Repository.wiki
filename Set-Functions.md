## **GUI Helper Reference Guide === セット関数**
### CreateGUI
> #### 1. 概要
>> GUIを定義するために初期化します。
>> <br>
>> これを書かないとエラーが出てしまうので**必ず実行してください**。
> 
> #### 2. 引数一覧
>> **CreateGUI**(<Span Title = "Function型">Content</Span>);
>> 
```
Content：Function型
```
> 
> #### 3. For Example
>> 
```JavaScript
function newLevel() {
	CreateGUI(function() {
		SetOnPopUpWindow(0,
			AddButton(0, "For Example", Size.Wrap, Color.White, function() {
				clientMessage("例題コード");
			}, function() {
				⏎
			})
		, Size.Wrap, Size.Wrap, Align.Right, Align.Center, 0, 0);
	});
}
```

### DeleteGUI
> #### 1. 概要
>> 指定したIDのGUIを消去します。
>> <br>
>> 尚、SetOnPopUpWindow関数を実行したGUIのみを対象とします。
> 
> #### 2. 引数一覧
>> **DeleteGUI**(<Span Title = "int型">ID</Span>);
>> 
```
ID：int型
```
> 
> #### 3. For Example
>> 
```JavaScript
function newLevel() {
	CreateGUI(function() {
		SetOnPopUpWindow(0,
			AddButton(0, "For Example", Size.Wrap, Color.White, function() {
				clientMessage("例題コード");
			}, function() {
				⏎
			})
		, Size.Wrap, Size.Wrap, Align.Right, Align.Center, 0, 0);
	});
}
⏎
function leaveGame() {
	DeleteGUI(0);
}
```

### DeleteAllGUI
> #### 1. 概要
>> 全てのGUIを消去します。
>> <br>
>> 尚、SetOnPopUpWindow関数を実行したGUIのみを対象とします。
>
> #### 2. 引数一覧
>> **DeleteAllGUI**();
>
> #### 3. For Example
>> 
```JavaScript
function newLevel() {
	CreateGUI(function() {
		SetOnPopUpWindow(0,
			AddButton(0, "ボタン増殖", 10, Color.White, function() {
				i++;
				⏎
				SetOnPopUpWindow(i,
					AddButton(i, i.toString(), 10, Color.Blue, function() {
						⏎
					}, function() {
						⏎
					})
				, Size.Wrap, 100, Align.Right, Align.Top, 0, 100 * i);
			}, function() {
				⏎
			})
		, Size.Wrap, 100, Align.Right, Align.Top, 0, 0);
	});⏎
}
⏎
function leaveGame() {
	DeleteAllGUI();
}
```

example:
```javascript
function cm(){clientMessage("テスト");}
function Longcm(){clientMessage("長押し");}
var i=0;
function setOPUW(){
  var a=AddButton(i, i+"番目のボタン", 15+i, Color.Black, cm, Longcm);
  SetOnPopUpWindow(i, a, Size.Wrap, Size.Wrap, Align.Right, Align.Center, 0, 0);
  i++;
}

function useItem(x,y,z,itemID) {
  if(itemID==280){
    CreateGUI(setOPUW);
  }
}

function leaveGame() {
  DeleteAllGUI();
}
```

### SetOnPopUpWindow
```
SetOnPopUpWindow(ID, Content, Width, Height, XAlign, YAlign, XPosition, YPosition);
```
* ポップアップウィンドウを設定する関数
* `DeleteGUI`もしくは`DeleteAllGUI`で消されるまでずっと表示される。
  * 例えワールドから出ても、消す動作をしていなければ**残る**。
* **この関数は必ず`CreateGUI`の中でのみ動かすこと**。
* `Content`にはプロパティ関数で作ったView型オブジェクトを入れる。
* `Width`は横幅を、`Height`は縦の長さをintで指定
* `XAlign, YAlign`はそれぞれ`XPosition, YPosition`の0の位置を指定
  * `XPosition`は正で右側に、負で左側に表示領域をずらす
  * `YPosition`は正で下側に、負で上側に表示領域をずらす

example:
```javascript
function cm(){clientMessage("テスト");}
function Longcm(){clientMessage("長押し");}
var i=0;
var j=1;
var k=1;
function setOPUW(){
  var XPosition=5*i*j;
  var YPosition=5*i*k;
  var a=AddButton(i, "x"+XPosition+" y"+YPosition, 15, Color.Black, cm, Longcm);
  SetOnPopUpWindow(i, a, Size.Wrap, Size.Wrap, Align.Center, Align.Center, XPosition, YPosition);
  i++;
  if(i%2==0){j=-j;}
  if(i%2==1){k=-k;}
}

function useItem(x,y,z,itemID) {
  if(itemID==280){
    CreateGUI(setOPUW);
  }
}
```

### SetOnDialog
```
SetOnDialog(ID, Title, Content);
```
* ダイアログを設定する関数
  * ダイアログはポップアップとは違い、ダイアログの外をタップすると消える。
* **この関数は必ず`CreateGUI`の中でのみ動かすこと**。
* `Content`にはプロパティ関数で作ったView型オブジェクトを入れる。
* ダイアログの上に`Title`が、その下に区切り線が表示される。
  * `Content`は区切り線の下の領域に表示される。

example:
```javascript
function cm(){clientMessage("テスト");}
function Longcm(){clientMessage("長押し");}
var i=0;
function setOPUW(){
  var a=AddButton(i, i+"番目のボタン", 15+i, Color.Black, cm, Longcm);
  SetOnDialog(i, "タイトル", a);
  i++;
}

function useItem(x,y,z,itemID) {
  if(itemID==280){
    CreateGUI(setOPUW);
  }
}
```