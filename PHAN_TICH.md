Phân tích và thiết kế: dọn danh sách đơn tại chỗ

1. Input / Output của các hàm

Hàm remove_cancelled(orders):
- Đầu vào: list orders chứa các bộ (mã đơn, trạng thái).
- Trả về khi hợp lệ: sửa trực tiếp trên orders để xóa mọi đơn có trạng thái đã hủy (không phân biệt hoa thường, bỏ khoảng trắng hai đầu), giữ nguyên thứ tự các đơn còn lại, và trả về số nguyên là số đơn đã xóa.
- Trong các bẫy:
  + Bẫy 1 (đơn hủy đứng liền nhau): xóa sạch tất cả không bỏ sót đơn nào.
  + Bẫy 2 (không có đơn hủy hoặc toàn bộ đều hủy): nếu không có đơn hủy thì trả về 0 và list giữ nguyên; nếu toàn bộ đều hủy thì trả về len(orders) và list thành rỗng [].
  + Bẫy 4 (sửa tại chỗ): biến ngoài vẫn trỏ đúng đối tượng list ban đầu (same is orders là True).

Hàm keep_last(orders, k):
- Đầu vào: list orders và số nguyên k.
- Trả về khi hợp lệ (0 < k < len(orders)): dời k đơn cuối lên đầu list theo đúng thứ tự, cắt phần dư và trả về số đơn cũ đã bỏ (len(orders) - k).
- Trong các bẫy:
  + Bẫy 3 (k ở biên): nếu k >= len(orders) thì giữ nguyên list và trả về 0; nếu k <= 0 thì xóa hết thành [] và trả về số đơn ban đầu của orders.
  + Bẫy 4 (sửa tại chỗ): giữ nguyên đối tượng list ban đầu.

Hàm cleanup_message(orders, k):
- Đầu vào: list orders và số nguyên k.
- Trả về: gọi tuần tự remove_cancelled(orders) và keep_last(orders, k) trên cùng list đó rồi trả về chuỗi Đã xóa <x> đơn hủy, bỏ <y> đơn cũ, còn <z> đơn.

2. Bản cũ (duyệt và gọi remove): vì sao bỏ sót, số tham chiếu phải dịch

Chạy tay bản cũ trên 7 đơn mẫu [(GF1, DONE), (GF2, CANCELLED), (GF3, cancelled), (GF4, DONE), (GF5, PENDING), (GF6, Cancelled), (GF7, DONE)]:
- Duyệt chỉ số 0 (GF1, DONE): giữ lại.
- Duyệt chỉ số 1 (GF2, CANCELLED): gọi orders.remove((GF2, CANCELLED)). List phải xóa GF2 và dồn 5 đơn phía sau (GF3, GF4, GF5, GF6, GF7) sang trái 1 ô (dịch 5 tham chiếu). Lúc này GF3 bị đẩy lên ngay vị trí số 1.
- Vòng lặp sang chỉ số 2: nhìn vào vị trí số 2 lúc này là GF4 (DONE), nên đơn GF3 đang ở vị trí 1 bị nhảy qua và BỎ SÓT hoàn toàn!
- Duyệt chỉ số 3 (GF5, PENDING): giữ lại.
- Duyệt chỉ số 4 (GF6, Cancelled): gọi orders.remove((GF6, Cancelled)), dồn GF7 sang trái 1 ô (dịch 1 tham chiếu).
- Sau đó kết thúc vòng lặp vì list chỉ còn 5 phần tử.
- Kết luận: bản cũ bỏ sót GF3 vì hai đơn hủy đứng liền nhau khiến đơn sau dồn lên đúng chỉ số vừa xóa, và phải dịch 5 + 1 = 6 tham chiếu (nếu list có 200.000 đơn mà 1/3 bị hủy thì tổng số lần dời phần tử lên tới hàng tỷ, chạy không nổi trong 1 giây).

3. Cách dọn một lượt tại chỗ bằng hai chỉ số và chạy tay ví dụ

Cách làm:
- Dùng hai biến chỉ số: read_idx chạy từ 0 đến len(orders) - 1 để đọc từng đơn; write_idx bắt đầu từ 0 để ghi các đơn hợp lệ (không bị hủy) dồn về đầu list.
- Ở mỗi bước, nếu đơn tại read_idx KHÔNG phải đơn hủy thì gán orders[write_idx] = orders[read_idx] rồi tăng write_idx lên 1; nếu là đơn hủy thì bỏ qua, chỉ có read_idx tăng.
- Sau khi read_idx đi hết list, tất cả đơn cần giữ đã nằm gọn từ vị trí 0 đến write_idx - 1. Số đơn đã xóa bằng len(orders) - write_idx. Cuối cùng dùng lệnh del orders[write_idx:] để cắt bỏ phần thừa ở đuôi tại chỗ.

Chạy tay trên 7 đơn mẫu (viết tắt tên mã, dấu * là đơn hủy):
- Ban đầu: read_idx = 0, write_idx = 0, list = [GF1, GF2*, GF3*, GF4, GF5, GF6*, GF7]
- Bước 1 (read=0, GF1 giữ): ghi vào ô 0, write lên 1 -> [GF1, GF2*, GF3*, GF4, GF5, GF6*, GF7]
- Bước 2 (read=1, GF2* hủy): bỏ qua, write giữ 1 -> [GF1, GF2*, GF3*, GF4, GF5, GF6*, GF7]
- Bước 3 (read=2, GF3* hủy): bỏ qua, write giữ 1 -> [GF1, GF2*, GF3*, GF4, GF5, GF6*, GF7]
- Bước 4 (read=3, GF4 giữ): ghi vào ô 1, write lên 2 -> [GF1, GF4, GF3*, GF4, GF5, GF6*, GF7]
- Bước 5 (read=4, GF5 giữ): ghi vào ô 2, write lên 3 -> [GF1, GF4, GF5, GF4, GF5, GF6*, GF7]
- Bước 6 (read=5, GF6* hủy): bỏ qua, write giữ 3 -> [GF1, GF4, GF5, GF4, GF5, GF6*, GF7]
- Bước 7 (read=6, GF7 giữ): ghi vào ô 3, write lên 4 -> [GF1, GF4, GF5, GF7, GF5, GF6*, GF7]
- Kết thúc vòng lặp: cắt đuôi del orders[4:] -> list còn [GF1, GF4, GF5, GF7], số đơn đã xóa = 7 - 4 = 3.

Chi phí lệnh cắt đuôi cuối cùng (del orders[write_idx:]):
- Lệnh del orders[write_idx:] chỉ xóa một lần ở cuối list (giải phóng n - write_idx ô cuối, không phải dồn phần tử nào đứng sau nữa vì phần sau không còn gì), tốn tối đa O(n) thao tác (cụ thể là O(số đơn bị xóa)).
- Vì bản thân vòng lặp duyệt n phần tử đã là O(n), nên cộng thêm lệnh cắt đuôi O(n) vẫn giữ nguyên độ phức tạp tổng của hàm là O(n), không làm thay đổi Big-O.

4. keep_last có ghi đè không và nhận xét cách dùng list comprehension

keep_last dời k đơn cuối lên đầu có bị ghi đè đơn chưa kịp dời không:
- Không bao giờ bị ghi đè. Vì ta chỉ thực hiện vòng lặp dời khi 0 < k < n, tức là khoảng cách dời dropped = n - k luôn lớn hơn 0.
- Ở mỗi lượt j chạy tăng dần từ 0 đến k - 1, chỉ số ghi là j luôn nhỏ hơn hẳn chỉ số đọc là dropped + j (vì dropped >= 1). Do đó tại thời điểm ghi đè vào vị trí j, dữ liệu cũ tại vị trí j thuộc phần đơn cũ cần bỏ (hoặc đã được đọc sang bên trái ở bước trước rồi nếu j >= dropped), không bao giờ ghi đè lên đơn mới chưa kịp dời.

Nhận xét về đề xuất viết orders = [o for o in orders if not is_cancelled(o[1])] bên trong hàm:
- Cách viết này KHÔNG đáp ứng yêu cầu sửa tại chỗ.
- Phép gán orders = [...] tạo ra một list hoàn toàn mới ở vùng nhớ khác rồi gán cho biến cục bộ orders bên trong hàm; biến ở bên ngoài (như biến same dùng để kiểm tra same is orders) vẫn trỏ tới list cũ chưa hề thay đổi. Nếu thử kiểm chứng same is orders sau khi gọi hàm sẽ ra False (muốn sửa tại chỗ bằng list mới bắt buộc phải gán slice orders[:] = [...], nhưng cách đó lại tốn O(n) bộ nhớ phụ, còn cách hai chỉ số chỉ tốn O(1) bộ nhớ phụ).

5. Bộ dữ liệu thử (phủ đủ 5 bẫy)

- Bẫy 1 (đơn hủy liền nhau): remove_cancelled([('GF1', 'DONE'), ('GF2', 'CANCELLED'), ('GF3', ' cancelled '), ('GF4', 'DONE')]) -> mong đợi trả về 2, list còn [('GF1', 'DONE'), ('GF4', 'DONE')]; chạy thật ra 2 và [('GF1', 'DONE'), ('GF4', 'DONE')].
- Bẫy 2a (không có đơn hủy): remove_cancelled([('GF1', 'DONE'), ('GF2', 'PENDING')]) -> mong đợi trả về 0, list giữ nguyên; chạy thật ra 0 và [('GF1', 'DONE'), ('GF2', 'PENDING')].
- Bẫy 2b (toàn bộ đều hủy): remove_cancelled([('GF1', 'CANCELLED'), ('GF2', 'cancelled')]) -> mong đợi trả về 2, list thành []; chạy thật ra 2 và [].
- Bẫy 3a (k >= số đơn): keep_last([('A', 'DONE'), ('B', 'DONE')], 5) -> mong đợi trả về 0, list giữ nguyên; chạy thật ra 0 và [('A', 'DONE'), ('B', 'DONE')].
- Bẫy 3b (k <= 0): keep_last([('A', 'DONE'), ('B', 'DONE')], 0) -> mong đợi trả về 2, list thành []; chạy thật ra 2 và [].
- Bẫy 4 (sửa tại chỗ): same = o; cleanup_message(o, 1) với o = [('A', 'DONE'), ('B', 'CANCELLED'), ('C', 'DONE')] -> mong đợi trả về "Đã xóa 1 đơn hủy, bỏ 1 đơn cũ, còn 1 đơn.", o là [('C', 'DONE')], same is o là True; chạy thật đúng hệt như vậy.
- Bẫy 5 (200.000 đơn trong 1 giây): chạy cleanup_message trên 200.000 đơn giả lập giữ 1.000 đơn cuối -> chạy thật xong dưới 1 giây, ra "Đã xóa 66667 đơn hủy, bỏ 132333 đơn cũ, còn 1000 đơn.", đơn đầu GF198500.

6. Độ phức tạp (theo n là số đơn, k là số đơn giữ lại)

- Bản cũ (duyệt và gọi remove mỗi khi gặp đơn hủy):
  Thời gian: O(n^2) (mỗi lần remove phải tìm và dồn tối đa n phần tử, lặp lại tới O(n) lần).
  Bộ nhớ phụ: O(1).
- Hàm remove_cancelled (hai chỉ số tại chỗ):
  Thời gian: O(n) (duyệt qua n đơn đúng 1 lượt, cắt đuôi 1 lần ở cuối).
  Bộ nhớ phụ: O(1) (chỉ dùng hai biến chỉ số và một biến đếm).
- Hàm keep_last:
  Thời gian: O(k) cho vòng dời (hoặc O(n) tính cả trường hợp cắt bỏ tới n - k phần tử ở cuối, gọn là O(n)).
  Bộ nhớ phụ: O(1) (chỉ dùng các biến chỉ số, dời trực tiếp trên list).
