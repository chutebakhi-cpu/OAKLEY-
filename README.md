# Máy chủ nhiều người chơi - Đấu Trường Đối Thủ

Máy chủ này lo 3 việc: **ghép trận ngẫu nhiên (PLAY ONLINE)**, **quản lý phòng bạn bè (mã 6 số)** và **chuyển tiếp trạng thái trận 1 chọi 1**.
Không cần cài thư viện nào, chỉ cần Node.js 16 trở lên.

## 1. Chạy thử trên máy bạn
```
cd server
node server.js          # mặc định cổng 8080 (đổi bằng biến PORT)
```
Mở `http://localhost:8080/health` để kiểm tra, sẽ thấy `{"ok":true,...}`.

Trong game: **Menu → CÀI ĐẶT → tab Máy chủ**, nhập `ws://localhost:8080` rồi bấm **Kiểm tra kết nối**.
(`ws://localhost` chỉ dùng được khi game chạy trên cùng máy. Hai máy khác nhau cần địa chỉ công khai.)

## 2. Đưa lên mạng để chơi với người khác
Chọn một dịch vụ chạy Node.js, ví dụ Render, Railway hoặc Fly.io:
1. Đưa thư mục `server` lên một repo GitHub.
2. Tạo "Web Service" Node trên dịch vụ đó, lệnh chạy: `npm start`.
3. Dịch vụ sẽ cấp địa chỉ dạng `https://ten-ban.onrender.com`. Địa chỉ cho game là **`wss://ten-ban.onrender.com`** (đổi `https` thành `wss`).
4. Nhập địa chỉ đó trong **Cài đặt → Máy chủ**, hoặc điền thẳng vào hằng số `MP_DEFAULT_SERVER` ở đầu phần mã "CHƠI VỚI NGƯỜI" trong `index.html` để mọi người chơi tự có sẵn.

> Game chạy trên https (GitHub Pages, ứng dụng APK) **bắt buộc dùng `wss://`**. Địa chỉ `ws://` sẽ bị trình duyệt chặn.

Muốn gộp chung một địa chỉ: chép `index.html` của game vào cạnh `server.js`, máy chủ sẽ tự phục vụ game ở trang chủ.

## 3. Giao thức (JSON qua WebSocket)
| Client → Server | Ý nghĩa |
|---|---|
| `hello {name}` | chào, nhận lại `welcome {id}` |
| `mm_join` / `mm_cancel` | vào / rời hàng chờ ghép trận |
| `room_create {map}` | tạo phòng bạn bè, nhận mã 6 số |
| `room_join {code}` | vào phòng bằng mã |
| `map {map}` | chủ phòng đổi bản đồ (`police` hoặc `city`) |
| `ready {v}` | sẵn sàng; cả hai sẵn sàng thì server gửi `start` |
| `leave` | rời phòng |
| `st {x,z,y,yaw,pitch,wi,hp}` | trạng thái của mình, ~15 lần/giây |
| `fire {w}` / `hit {dmg}` / `dead` | bắn / trúng đối thủ / bị hạ |

| Server → Client | Ý nghĩa |
|---|---|
| `welcome`, `mm_wait`, `room`, `err`, `start` | trạng thái ghép trận, phòng, bắt đầu trận |
| `st`, `fire`, `hit` | chuyển tiếp từ đối thủ |
| `round {scores,killer}`, `end {scores,winner}` | điểm số; ai đủ 5 điểm thắng |
| `peer_left` | đối thủ thoát giữa trận |

## 4. Giới hạn hiện tại
- Chỉ 1 chọi 1. Việc tính trúng đạn do máy của người bắn quyết định (client-authoritative), nên **chưa chống gian lận**. Máy chủ chỉ giới hạn giá trị và tần suất gói tin.
- Chưa có tài khoản dùng chung giữa các máy, bảng xếp hạng hay tự kết nối lại khi rớt mạng.
- Khi một người bấm tạm dừng, nhân vật của họ đứng yên trong trận (đối thủ vẫn chơi bình thường).
