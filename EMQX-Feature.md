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
發布者發布訊息時，如果 `Retained` 標記被設定為 `true`，則該訊息即是 MQTT 中的保留訊息（Retained Message）。MQTT 伺服器會*為每個主題(topic)*儲存最新一則保留訊息（Retained Message），以方便訊息發布後才上線的用戶端在訂閱主題時仍可接收到該訊息。

![](https://assets.emqx.com/images/f0d556a72ee7d9f1fe609659aa7ed2a9.png?imageMogr2/thumbnail/1520x) from "emqx office"

>MQTT 5.0 新增了訊息過期間隔屬性，發佈時可使用該屬性設定訊息的過期時間，不管訊息是否為保留訊息，都會在過期時間後自動被刪除。

## Will Message
解決了只有服務端才能知道客戶端是否在線的問題，使我們能夠為意外離線的客戶端優雅地完成善後事宜。

客戶端可以在連線時在服務端中註冊一個遺囑訊息（Will Message），與普通訊息類似，我們可以設定遺囑訊息的主題（topic）、有效載荷（Payload）等等。*當該客戶端意外斷開連接，服務端就會向其他訂閱了相應主題的用戶端發送此遺囑訊息*。這些接收者也因此可以及時採取行動，例如向使用者發送通知、切換備用設備等等。

### 客户端在連線時指定遺囑訊息
遺囑訊息在客戶端發起連線時指定，它和 `Client ID`、`Clean Start` 這些欄位一起包含在客戶端發送的 `CONNECT` 訊息中。與普通訊息一樣，可以為遺囑訊息設定主題（Will Topic）、保留訊息標識位（Will Retain）、屬性（Will Properties）、QoS（Will QoS）和有效載荷（Will Payload）。

![](https://assets.emqx.com/images/0dcc740dabb41cfee950b1a0d71bc304.jpg?imageMogr2/thumbnail/1520x)

>遺囑訊息總是在客戶端「死亡」後被發布，在某種意義上，它也是客戶端發出的最後一個訊息。

### 服務端在連接意外關閉時發布遺囑消息
*如果客戶端在連線時指定了遺囑訊息，那麼服務端就會將該遺囑訊息儲存在相應的會話中*，直到以下任一條件滿足時發布它：
- 服務端偵測到了一個 I/O 錯誤或網路故障 
- 客戶端在 Keep Alive 時間內未能通訊 
- 客戶端在沒有發送 Reason Code 為 0x00（正常關閉）的 DISCONNECT 封包的情況下關閉了網路連接 
- 服務端在未收到 Reason Code 為 0x00（正常關閉）的 DISCONNECT 封包的情況下關閉了網路連接，例如客戶端的封包或行為不符合協定要求而被服務端關閉連線。

只要網路連線在服務端沒有收到 Reason Code 為 0x00 的 DISCONNECT 封包的情況下關閉，那麼服務端都需要發送遺囑訊息。 
當客戶端完成了預定的工作準備正常下線時，可以發送一個 Reason Code 為 0x00 的 DISCONNECT 封包然後關閉網路連接，*避免服務端因此發布遺囑消息*。

### 遺囑訊息與會話
*遺囑訊息是服務端會話狀態的一部分，當會話結束遺囑訊息也無法繼續單獨存在*。

服務端最終何時發布遺囑訊息，取決於 *Will Delay Interval* 到期和會話結束這兩種情況誰先發生。

## 訪問控制

### [Authentication](https://www.emqx.io/docs/en/latest/access-control/authn/authn.html)

身分認證，用於阻止非法使用著存取。有密碼認證、JWT 任整等方式

### [Authorization](https://www.emqx.io/docs/en/latest/access-control/authz/authz.html)

是指對 MQTT 用戶端的發布和訂閱操作進行權限控制。可藉由內建資料庫、檔案、或透過整合 MySQL、PostgreSQL、MongoDB 和 Redis 進行授權相關操作。

### [Banned Client](https://www.emqx.io/docs/en/latest/access-control/blacklist.html)

黑名單功能，使用者可以透過 Dashboard 和 HTTP API 將指定客戶端加入黑名單以拒絕該客戶端訪問，除了 Client Id 外，還支援 username 甚至是 IP。