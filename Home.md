# ～GUI Helper Wiki～
GUI Helper Wiki へようこそ！
<br>
このサイトは**GUI Helper**についてまとめています。

**GUI Helper**で皆様のModdingが進みますように.....
****************************************************************************************************
## _1. GUI Helperとは？_
> GUI Helperとは**MineCraft PE**で使えるScript Mod用の**テンプレート**です。
> <br>
> GUI Helperを使うことによって、今まで出来なかったコードの簡略化が可能となります。
> <br>
> 例えばこのようなコード(コード
```JavaScript
var a = com.mojang.minecraftpe.MainActivity.currentMainActivity.get();
var buttonset = false;
⏎
function modTick() {
    if(getCarriedItem() == アイテムID && !buttonset) {
        GUI();
        buttonset = true;
    } else if(buttonset && getCarriedItem() !== アイテムID) {
        CloseGUI();
        buttonset=false;
    }
}
⏎
function GUI() {
    a.runOnUiThread(
        new java.lang.Runnable({
            run:function() {
                try {
                    c = new android.widget.Button(a);
                    c.setText("ボタンの文字");
                    d = new android.view.View.OnClickListener() {
                        onClick:function() {
                            //ボタンを押したとき起こすこと
                        }
                    }
                    c.setOnClickListener(d);
                    e = new android.widget.PopupWindow(c,100,50);
                    e.showAtLocation(a.getWindow().getDecorView(), android.view.Gravity.RIGHT | android.view.Gravity.BOTTOM, 0, 0);
                } catch(f) {
                    clientMessage(f);
                }
            }
        })
    )
}
⏎
function CloseGUI() {
    a.runOnUiThread(
        new java.lang.Runnable({
            run: function() {
                try {
                    e.dismiss();
                } catch(er) {
                    clientMessage(er);
                }
            }
        })
    );
}﻿
```