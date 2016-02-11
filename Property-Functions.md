## GUI Helper Reference Guide === プロパティ関数(GUIHelper.Property.*)
このページは編集中です。間違いを含んでいる可能性があります。
### 概要
 SetOnPupUpWindow関数やSetOnDialog関数はView型オブジェクトを引数に取る。<br>
 プロパティ関数はこのView型オブジェクトを生成し、戻り値として返す関数である。<br>
 また、生成される過程で、Viewはグローバルスコープにある各プロパティの名前の配列に格納される。<br>
 なので、以下のコード.1とコード.2、コード.3は同じ挙動を示す。<br>
コード.1:
```javascript
function a() {
  SetOnPopUpWindow(0,
    AddButton(0, "For Example", Size.Wrap, Color.White, function() { clientMessage("例題コード"); }, function() {}),
    Size.Wrap, Size.Wrap, Align.Right, Align.Center, 0, 0
  );
}
CreateGUI(a);
```
コード.2:
```javascript
AddButton(0, "For Example", Size.Wrap, Color.White, function() {clientMessage("例題コード");}, function() {});
function a() {
  SetOnPopUpWindow(0,
    Buttons[0],
    Size.Wrap, Size.Wrap, Align.Right, Align.Center, 0, 0
  );
}
CreateGUI(a);
```
コード.3:
```javascript
var b =AddButton(0, "For Example", Size.Wrap, Color.White, function() {clientMessage("例題コード");}, function() {});
function a() {
  SetOnPopUpWindow(0,
    b,
    Size.Wrap, Size.Wrap, Align.Right, Align.Center, 0, 0
  );
}
CreateGUI(a);
```
##関数リスト
| 関数名 | 引数(int型=整数値、String型=文字列、float型=小数点を持つ数、boolean型=真理値、const型=定数、func型=関数、View型=ビュー) | 戻り値（View型） |
| :---: | :---: | :---: |
| [AddTextView] (#addtextview) | int ID, String Text, float TextSize, const Color, const XTextAlign, const YTextAlign, func Fuc, func LongFuc | TextViews[ID] | 
| [AddButton] (#addbutton) | int ID, String Text, float TextSize, const Color, func Fuc, func LongFuc | Buttons[ID] | 
| [AddToggle] (#addtoggle) | int ID, String Text1, String Text2, float TextSize1, float TextSize2, const Color1, const Color2, func Fuc1, func Fuc2, func LongFuc | Toggles[ID] | 
| [AddTouch] (#addtouch) | int ID, String Text, float TextSize, const Color, func TouchFuc, func ReleaseFuc | Touchs[ID] | 
| [AddEditText] (#addedittext) | int ID, String Text, const Color, const BackGroundColor | EditTexts[ID] |
| [AddCheckBox] (#addcheckbox) | int ID, boolean Value, func ChangeFuc | CheckBoxes[ID] | 
| [AddSeekBar] (#addseekbar) | int ID, int Value, int MaxValue, func DragFuc, fun TouchFuc, func ReleaseFuc | SeekBars[ID] | 
| [AddProgressBar] (#addprogressbar) | int ID, int Value, int MaxValue, String Size, const Color | ProgressBars[ID] | 
| [AddImageButton] (#addimagebutton) | int ID, String Mode, String URL | ImageButtons[ID] | 
| [AddImageView] (#addimageview) | int ID, String Mode, String URL | ImageViews[ID] | 
| [AddLinearLayout] (#addlinearlayout) | int ID, String Type, View Content | LinearLayouts[ID] | 
| [AddScrollView] (#addscrollview) | int ID, View Content | ScrollViews[ID] | 

### AddTextView
```
AddTextView(ID, Text, TextSize, Color, XTextAlign, YTextAlign, Fuc, LongFuc);
```
* 文字列を表示するViewを作る。
  * 第二引数`Text`は、厳密に言うとCharString型らしい。
* 触った時に`Fuc`、長押しした時に`LongFuc`が働くらしい。
  * `Fuc, LongFuc`には引数は渡されない。

example:
```javascript
function cm(){clientMessage("テスト");}
function Longcm(){clientMessage("長押し");}
AddTextView(0, "文字列", 15, Color.Black, Align.Center, Align.Center, cm, Longcm);
```


### AddButton
```
AddButton(ID, Text, TextSize, Color, Fuc, LongFuc);
```
* ボタンを表示するViewを作る。
  * 第二引数`Text`は、厳密に言うとCharString型らしい。
* 触った時に`Fuc`、長押しした時に`LongFuc`が働くらしい。
  * `Fuc, LongFuc`には引数は渡されない。

example:
```javascript
function cm(){clientMessage("テスト");}
function Longcm(){clientMessage("長押し");}
AddButton(0, "ボタン", 15, Color.Black, cm, Longcm);
```

### AddToggle
```
AddToggle(ID, Text1, Text2, TextSize1, TextSize2, Color1, Color2, Fuc1, Fuc2, LongFuc);
```
* 押す度に表示文字列が交互に入れ替わるボタンを表示するViewを作る。
  * 簡単に言うとON/OFFボタンみたいな物
* 文字列の初期値は`Text1`で、押すと`Fuc1`が実行され`Text2`の表示に切り替わる
  * `Text2`の時に押すと`Fuc2`が実行され`Text1`の表示に切り替わる
* 長押しした時に`LongFuc`が働くらしい。
  * `Fuc1, Fuc2, LongFuc`には引数は渡されない。

example:
```javascript
function cmON(){clientMessage("OFFにしました。");}
function cmOFF(){clientMessage("ONにしました。");}
function Longcm(){clientMessage("長押し");}
AddToggle(0, "ON", "OFF", 15, 10, Color.Red, Color.Blue, cmON, cmOFF, Longcm);
```

### AddTouch
```
AddTouch(ID, Text, TextSize, Color, TouchFuc, ReleaseFuc);
```
* 触った時と離した時に機能する文字列を表示するViewを作る。
* 触った時に`TouchFuc`、離した時に`ReleaseFuc`が働くらしい。
  * `TouchFuc, ReleaseFuc`には引数は渡されない。

example:
```javascript
function Touchcm(){clientMessage("触った");}
function Releasecm(){clientMessage("離した");}
AddTouch(0, "タッチ", 15, Color.Black, Touchcm, Releasecm);
```

### AddEditText
```
AddEditText(ID, Text, Color, BackGroundColor);
```
* 編集可能な文字列を表示するViewを作る。

example:
```javascript
AddEditText(0, "//入力欄", Color.Black, Color.LightGray);
```

### AddCheckBox
```
AddCheckBox(ID, Value, ChangeFuc);
```
* □チェックボックスを表示するViewを作る。
* 第二引数`Value`はboolean型、チェックボックスの初期値。
  * チェック有 `true`
  * チェック無 `false`
  * `ChangeFuc`には引数は渡されない。

example:
```javascript
var a=true;
function Changecm(){a=!a,clientMessage("チェックボックスの中身は"+a?"true":"false");}
AddCheckBox(0, a, Changecm);
```

### AddSeekBar
```
AddSeekBar(ID, Value, MaxValue, DragFuc, TouchFuc, ReleaseFuc);
```
* シークバーを表示するViewを作る。
  * ―――●――――――　こんな感じ、色は青。
  * 第二引数`Value`は●の初期位置、`MaxValue`は最大値。
* 触った時に`TouchFuc`、ドラッグした時に`DragFuc`、離した時に`ReleaseFuc`が働くらしい。
  * ` DragFuc, TouchFuc, ReleaseFuc`には引数は渡されない。

example:
```javascript
function Dragcm(){clientMessage("ドラッグ");}
function Touchcm(){clientMessage("触った");}
function Releasecm(){clientMessage("離した");}
AddSeekBar(0, 5, 20, Dragcm, Touchcm, Releasecm);
```

### AddProgressBar
```
AddProgressBar(ID, Value, MaxValue, Size, Color);
```
* 進捗状況、プログレスバーを表示するViewを作る。
* 第４引数の`Size`は特殊で、４つの文字列のどれかを選ぶ。
  * `"small"` 小さい
  * `"normal"` 中くらい
  * `"large"` 大きい
  * `"horizontal"` 水平

example:
```javascript
AddProgressBar(0, 50, 100, "normal", Color.Blue);
```

### AddImageButton
```
AddImageButton(ID, Mode, URL);
```
* 画像のボタンを表示するViewを作る。
* 第２引数の`Mode`は２つの文字列のどれかを選ぶ。
  * `"local"` 端末内の画像を取得する
  * `"network"` ネットの画像を取得する
* `URL`には画像ファイルのアドレスを入れる。

example:
```javascript
var localImage = java.io.File(android.os.Enviroment.getExternalStrageDirectory().SDcard.GetAbsolutePath()+"/game/com.mojang/localImage.jpg");
var networkImage = "http://www.hogehoge.com/networkImage.jpg";
AddImageButton(0, "local", localImage);
AddImageButton(1, "network", networkImage);
```

### AddImageView
```
AddImageView(ID, Mode, URL);
```
* 画像を表示するViewを作る。
* 第２引数の`Mode`は２つの文字列のどれかを選ぶ。
  * `"local"` 端末内の画像を取得する
  * `"network"` ネットの画像を取得する
* `URL`には画像ファイルのアドレスを入れる。

example:
```javascript
var localImage = java.io.File(android.os.Enviroment.getExternalStrageDirectory().SDcard.GetAbsolutePath()+"/game/com.mojang/localImage.jpg");
var networkImage = "http://www.hogehoge.com/networkImage.jpg";
AddImageView(0, "local", localImage);
AddImageView(1, "network", networkImage);
```

### AddLinearLayout
```
AddLinearLayout(ID, Type, Content);
```
* 複数のViewを並べて表示するViewを作る。
* 第２引数の`Type`には３つの文字列のどれかを選ぶ。
  * `"vertical"` 上から下に並べる
  * `"horizontal"` 左から右に並べる
  * `"normal"` 普通に並べる（`"horizontal"`と同じ？）
* `Content`にはViewが入った配列を入れる。

example:
```javascript
var viewArray=[];
var a=true;
function cm(){clientMessage("テスト");}
function Longcm(){clientMessage("長押し");}
function Changecm(){a=!a,clientMessage("一番下にあるチェックボックスの中身は"+a?"true":"false");}
viewArray[0]=AddTextView(0, "上", 15, Color.Black, Align.Center, Align.Center, cm, Longcm);
viewArray[1]=AddButton(0, "真ん中", 15, Color.Blue, cm, Longcm);
viewArray[2]=AddCheckBox(0, a, Changecm);
AddLinearLayout(0, "vertical", viewArray);
```

### AddScrollView
```
AddScrollView(ID, Content);
```
* 複数のViewをスクロール表示させるViewを作る。
* `Content`にはViewが入った配列を入れる。

example:
```javascript
function cm(){clientMessage("テスト");}
function Longcm(){clientMessage("長押し");}
var viewArray=[];
for(var i=0;i<100;i++){
viewArray[i]=AddTextView(i, "第"+i+" View", 15, Color.Black, Align.Center, Align.Center, cm, Longcm);
}
AddScrollView(0, viewArray);
```
