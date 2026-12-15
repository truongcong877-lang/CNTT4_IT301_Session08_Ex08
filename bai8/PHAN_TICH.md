# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?

sau play_first()current trỏ tới ZM001
sau next_song() current trỏ tới ZM002
prev_song() đang sao chếp mã của next_song() nên current trỏ tới ZM003

## 2. Dòng lệnh cần sửa trong prev_song

cần sửa dòng self.current = self.current.next thành self.current = self.current.prev kèm với kiểm tra self.current is none và self.current.prev is none

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?

ở lần bất thứ 2 current đang ở ZM003 cuối danh sách mà prev_song() đang chép mã của next_song() nên bị báo lỗi

## 4. Vì sao phải kiểm tra biên trước khi dời current?

nếu gán trước current sẽ thành none làm mất dấu bài đang chạy và khi chạy self.current.next / self.current.prev / self.current.value sẽ bị lỗi vì current đang none

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current

khi self.current is not none
đang ở bài cuối: self.current.next is none
đang ở bài đầu: self.current.prev is none

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?

khi trình phát bài mới self.head / self.tail / self.current đều là none
trong mã cũ, gọi new_player.next_song() sẽ thực thi self.current = self.current.next và báo lỗi

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

trong mã cũ, khi danh sách rỗng self.current = self.head gán self.current = None, sau đó dòng "Đang phát: " + self.current.value gây AttributeError
cách sửa: kiểm tra if self.head is None: trước tiên; nếu rỗng thì giữ self.current = None và trả về "Danh sách phát đang trống."

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

Trên danh sách liên kết đôi với con trỏ current, mỗi lần bấm nút chỉ tốn $O(1)$ bước bất kể danh sách có 3 hay 3.000 bài, còn nếu dùng danh sách liên kết đơn thì nút "Bài trước" tốn tới $O(n)$ bước ở trường hợp xấu nhất vì không có con trỏ prev và phải duyệt từ đầu danh sách để tìm node đứng trước

## Bảng trạng thái (nên điền)

| Thao tác            | current trước | current sau | Thông báo trả về                     |
| ------------------- | ------------- | ----------- | ------------------------------------ |
| play_first()        | None          | ZM001       | đang phát: ZM001                     |
| next_song()         | ZM001         | ZM002       | đang phát: ZM002                     |
| prev_song()         | ZM002         | ZM001       | đang phát: ZM001                     |
| prev_song()         | ZM001         | ZM001       | đã ở bài đầu, không thể mở bài trước |
| next_song() ở ZM003 | ZM003         | ZM003       | đã ở bài cuối, không thể chuyển tiếp |
