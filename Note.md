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
        address sender, // 一番上に移動
        address receiver, // 一番上に移動
        uint256 depositInWei,
        uint256 timestamp,
        string text,
        bool isPending
    );
```

理由
フロントエンド側のイベントリスナーの挙動がおかしかったため。  
なぜかはわからない。

修正前のイベントリスナの引数  
addressはstringで受け取れると認識していたがBigNumberでないと動かなかった。
```diff
    const onNewMessage = (
      depositInWei: BigNumber,
      timestamp: BigNumber,
      text: string,
      isPending: boolean,
      sender: BigNumber, // ここがstringではなくBigNumberでないとイベントリスナが動かなかった
      receiver: BigNumber // ここがstringではなくBigNumberでないとイベントリスナが動かなかった
    ) => {
      // ...
    };
```

修正後のイベントリスナの引数
```
  useEffect(() => {
    // NewMessageのイベントリスナ
    const onNewMessage = (
      sender: string,
      receiver: string,
      depositInWei: BigNumber,
      timestamp: BigNumber,
      text: string,
      isPending: boolean
    ) => {
      // ...
    };
```
