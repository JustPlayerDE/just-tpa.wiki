This translation was provided by [Nuyan0891](https://github.com/Nuyan0891) ([#8](https://github.com/JustPlayerDE/justplayer-tpa/issues/8))

```yaml
messages:
  prefix: §8[§6JustTPA§8] §7
  reloaded: Configuration重新讀取完成
  usages:
    tpa: 'Usage: /tpa <player>'
    tpahere: 'Usage: /tpahere <player>'
    tpaccept: 'Usage: /tpaccept 接來接受傳送請求 /tpaccept <player>'
  errors:
    player-required: 需要有權限才能使用此指令
    player-not-found: 查無此玩家
    player-self-request: 無法傳送要求給自己
    request-pending: 已經發出傳送要求
    request-not-found: 你沒有需要回復的請求
    return-not-found: 請求無法完成，空間不足或是傳送已過期
    request-not-found-by: 你沒有來自%playername%的請求.
    cooldown: 等待%seconds% 秒後發起新的要求.
  request:
    sent: 發送請求到%playername%對方有 %seconds%秒來接受.
    return: 你將返回道上一個地點
    received: 已收到%playername% 的傳送請求，該請求在%seconds% 秒後過期
    accept: 輸入 /tpaccept 來接受傳送請求
    deny: 輸入 /tpadeny 拒絕傳送請求
    denied-by: '%playername%拒絕傳送請求.'
    denied: 拒絕來自%playername%的傳送請求.
    warning-tpa-here: 警告，如果你接受請求，將被傳送到%playername%的身邊.
    canceled: 傳送取消
    canceled-by: '%playername%取消了傳送.'
    accepted: 接受%playername%.的傳送請求
    accepted-by: 您的傳送請求已被 %playername% 接受。.
    timeout-to: 您向 %playername% 發出的傳送請求已逾時.
    timeout-from: 來自 %playername% 的傳送請求已逾時.
    teleported-to: 您已傳送至 %playername%身邊.
    teleported-from: '%playername% 已傳送至您身邊.'
    moved-return: 由於您已移動，傳送已取消。.
    moved-to: 傳送至 %playername% 的計畫已取消，因為你已移動.
    moved-from: 由於 %playername% 已移動，傳送已取消.
    wait-to: 請站立不動 %time% 秒以傳送至 %playername%.
    wait-to-here: 請靜止站立 %time% 秒，以便 %playername% 傳送到您身邊.
    wait-from: '%playername% 將在 %time% 秒後傳送.'
    wait-from-here: 您將在 %time% 秒後傳送至 %playername%.
    wait-return: 您將在 %time% 秒後返回。請不要移動l.
```