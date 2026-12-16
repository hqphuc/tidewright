# Tidewright (Nguồn: https://github.com/ngothanhtung)

> *The Long Gale has put out every light in the Thrumming Isles. You carry the last flame.*
>
> Cơn Bão Dài đã dập tắt mọi ngọn đèn trên quần đảo Thrumming. Bạn mang ngọn lửa cuối cùng.

**Tidewright** là một game 3D chạy trên trình duyệt: bạn điều khiển một chiếc thuyền buồm nhỏ băng qua biển bão ban đêm để thắp lại các ngọn hải đăng.
---

## Mục lục

- [Nội dung game](#nội-dung-game)
- [Điều khiển](#điều-khiển)

---

## Nội dung game

### Bối cảnh

Quần đảo **Thrumming Isles** chìm trong một cơn bão kéo dài. Người chơi là một *tidewright* trùm mũ trùm đầu, ngồi lái chiếc thuyền gỗ nhỏ mang theo một chiếc đèn bão ở mũi thuyền: đó là ngọn lửa cuối cùng còn cháy.

### Mục tiêu

1. **Thắp 5 ngọn hải đăng vòng ngoài** trên 5 hòn đảo:
   | Đảo | Ghi chú |
   |---|---|
   | Gull's Rest | đảo thấp phía tây nam |
   | Corrie Skerry | đảo nhiều đỉnh phía tây bắc |
   | Mourn Holm | xa nhất về phía bắc |
   | Saltlathe | phía đông, vách thoải |
   | Thrum Rock | phía đông nam, đá lởm chởm |
2. Mỗi ngọn hải đăng có một **vòng phao (kindling ring)**. Lái thuyền vào giữa vòng, giảm tốc và **giữ phím Space** khoảng 3 giây để mồi lửa.
3. Khi đủ 5 ngọn, cơn bão dồn sức cuối cùng về đảo trung tâm **Lanternhead**. Thắp **The Heartlight** (ngọn đèn trung tâm) sẽ phá tan cơn bão: một vòng sáng lan ra tới tận chân trời, rồi bình minh lên.
4. Sau phần kết, có thể chọn **"Sail on"** để tiếp tục tự do dạo quanh quần đảo đã sáng đèn.

### Cơ chế sinh tồn

- **Dầu đèn (oil):** cạn dần theo thời gian (~7 phút nếu trời không mưa) và cạn nhanh hơn khi mưa. Nạp lại bằng cách vớt các **phao storm-glass** phát sáng trôi trên biển, hoặc thắp một ngọn hải đăng. Đèn tắt thì người chơi được hồi sinh tại ngọn hải đăng gần nhất đã thắp.
- **Thân thuyền (hull):** hư hại khi va vào đá hoặc bờ với tốc độ đủ lớn, và được sửa dần khi neo đậu tại hải đăng đã thắp.
- **The Maw:** một xoáy nước nguy hiểm kéo thuyền vào. Phải giữ buồm và lái cắt ngang dòng chảy.
- **Rìa thế giới:** đi quá xa (~1250 m) thì cơn bão đẩy thuyền quay lại.
- Đá ngầm và các bãi đá hoang (The Teeth, Widow's Comb, Hag Stones, Gannet Stacks) rải rác khắp vùng biển.

### Mô phỏng thuyền buồm

Game mô phỏng việc đi buồm theo lối "arcade nhưng có cơ sở":

- **Góc gió (points of sail):** tốc độ phụ thuộc góc giữa hướng thuyền và hướng gió. Nhanh nhất ở *broad reach* (gió xiên sau, tối đa ~11 m/s).
- **In irons:** không thể đi thẳng ngược gió; buồm phất phơ và thuyền chỉ được đẩy chậm bằng mái chèo (~2,9 m/s).
- **Gybe:** cần buồm tự lật mạn khi gió đổi bên.
- **Lướt sóng:** độ dốc sóng dọc sống thuyền đẩy thuyền tăng/giảm tốc. Thân thuyền nhấp nhô, chúc, nghiêng theo mô hình lò xo–giảm chấn (heave/pitch/roll).
- **Weather director:** điều phối các cơn giật gió (gust), mưa giông (squall), sấm chớp, và cường độ bão giảm dần theo tiến độ (mỗi ngọn đèn được thắp làm bão dịu đi).

### Giao diện

Phong cách **"đồng thau & giấy da" (brass-and-vellum)**: màn hình tiêu đề, HUD dạng la bàn dải băng, đồng hồ dầu/thân thuyền, **hải đồ (sea chart)** vẽ trên canvas 2D, màn hình tạm dừng và phần kết. Có chế độ **cảm ứng** (joystick ảo + nút Kindle) tự bật khi chạm màn hình.

---

## Điều khiển

| Phím | Chức năng |
|---|---|
| `A` / `D` hoặc `←` / `→` | Bẻ lái |
| `W` / `S` hoặc `↑` / `↓` | Kéo thêm buồm / hạ bớt buồm |
| `Space` (giữ) | Mồi lửa hải đăng khi ở trong vòng phao |
| `C` | Mở/đóng hải đồ |
| `M` | Bật/tắt âm thanh (lưu trong `localStorage`) |
| `Esc` / `P` | Tạm dừng |
| `Enter` / `Space` | Bắt đầu ở màn hình tiêu đề |

**Cảm ứng:** ngón cái trái là cần lái (trượt ngang để lái, đẩy lên để thêm buồm), ngón cái phải giữ nút **Kindle**, kéo trên mặt biển để xoay camera.
