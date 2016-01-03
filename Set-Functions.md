## **GUI Helper Reference Guide === セット関数**
### CreateGUI
> #### 1. 概要
>> GUIを定義するために初期化します。
>> <br>
>> これを書かないとエラーが出てしまうので**必ず実行してください**。
>
> #### 2. 引数一覧
>> **CreateGUI**(<Span Title = "Function型">Content</Span>);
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
>> IDを指定したGUI(SetOnPopUpWindowをしたGUI)を消去します。
>
> #### 2. 引数一覧
>> **DeleteGUI**(<Span Title = "int型">ID</Span>);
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
	DeleteGUI(0)
}
```