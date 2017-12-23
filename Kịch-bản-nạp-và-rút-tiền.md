# Nạp tiền vào tài khoản

1. Người dùng lấy địa chỉ do hệ thống phát sinh để yêu cầu một ai đó chuyển tiền vào. Người dùng **KHÔNG** được biết public và private key của địa chỉ này

2. Hệ thống nhận được thông tin nhận tiền vào địa chỉ này (thông qua WebSocket API của blockchain) => cập nhật số dư của địa chỉ => tạo giao dịch **Nạp tiền** (đây là danh sách do hệ thống của bạn quản lý) và cộng số dư tài khoản cho người dùng.

3. Gửi email thông báo tài khoản được nạp tiền (không bắt buộc)

# Rút tiền khỏi tài khoản

1. Người dùng tạo yêu cầu rút tiền khỏi tài khoản với số tiền không lớn hơn số dư hiện có

2. Gửi email đề nghị xác nhận việc chuyển tiền (tương tự quên mật khẩu) và/hoặc 2FA

3. Sau khi nhận được xác nhận email và/hoặc 2FA, hệ thống tạo giao dịch **Rút tiền** với trạng thái `khởi tạo` và tạm trừ số dư tài khoản của người dùng (số dư khả dụng)

4. Hệ thống tạo giao dịch chuyển tiền với nguồn tiền từ các địa chỉ đang có => đẩy thông tin giao dịch lên blockchain. Cập nhật trạng thái giao dịch **Rút tiền** sang `đang xử lý` => gửi email thông báo (không bắt buộc)

5. Khi giao dịch chuyển tiền được blockchain xác nhận, chính thức trừ số dư tài khoản của người dùng và chuyển giao dịch **Rút tiền** sang trạng thái `hoàn thành` => gửi email thông báo (không bắt buộc)