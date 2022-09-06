### イベント引数の要素の順番について  

修正前
```
    event NewMessage(
        uint256 depositInWei,
        uint256 timestamp,
        string text,
        bool isPending,
        address sender,
        address receiver
    );
```

修正後
```diff
    event NewMessage(
+        address sender,
+        address receiver,
        uint256 depositInWei,
        uint256 timestamp,
        string text,
        bool isPending
    );
```

理由
フロントエンド側のイベントリスナーの挙動がおかしかったため。

修正前のイベントリスナの引数
```diff
    const onNewMessage = (
      depositInWei: BigNumber,
      timestamp: BigNumber,
      text: string,
      isPending: boolean,
+      sender: BigNumber, // ここがstringではなくBigNumberでないとイベントリスナが動かなかった
+      receiver: BigNumber // ここがstringではなくBigNumberでないとイベントリスナが動かなかった
    ) => {
      // ...
    };
```

