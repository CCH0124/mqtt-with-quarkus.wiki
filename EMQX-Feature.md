## QOS
- QoS 0 訊息最多傳一次
- QoS 1 訊息傳遞至少一次
- QoS 2 訊息僅傳送一次

## Clean Session
Clean Session 是用來控制會話狀態生命週期的標示
- true 時表示建立新的會話，當用戶端中斷連線時，會話就會自動銷毀
- false 時表示建立持久會話，在客戶端斷開連線後會話仍然保持，直到會話逾時登出

>恢復的前提是 Client Id 需要與先前是保持一致，否則會建立一個新的會話

MQTT 5.0 中將 Clean Session 拆分成了 `Clean Start` 和 `Session Expiry Interval`。

- Clean Start 用於指定連線時是建立一個全新的會話還是嘗試重複使用已存在的會話
- Session Expiry Interval 用來指定網路連線中斷後會話的過期時間

## Keep Alive

MQTT 協定基於 TCP。在某些情況下可能會出現半連接狀況，也就是指某一方的連結已經斷開或沒有建立，而另外一方的連結卻依然維持著，此時會出現非斷開的該方不斷發送訊息至斷開的那方，導致沒意義的傳輸，因此提供了 Keep Alive 機制，使客戶端和 MQTT 伺服器可以判定目前是否有半連線問題，從而關閉對應連線。

Keep Alive 是 0~65535 的整數值，代表客户端發送兩次 MQTT 協定封包之間的最大間隔時間。

而 Broker 在收到客戶端的連線要求後，會檢查可變頭部中的 Keep Alive 欄位值，如果有值，則 Broker 將會啟用 Keep Alive 機制。

*Keep Alive 通常也可以與遺囑訊息結合使用，透過遺囑訊息，設備可將自己的意外斷線情況及時通知第三方。*


## Retained Message

## Will Message
解決了只有服務端才能知道客戶端是否在線的問題，使我們能夠為意外離線的客戶端優雅地完成善後事宜。
