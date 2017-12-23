# Số dư

## Số dư địa chỉ

Blockchain không lưu trữ số dư của một địa chỉ mà chỉ ghi nhận các giao dịch chuyển tiền đến địa chỉ thông qua transaction output dạng `ADD [địa chỉ]`. Do đó:

- Xuất hiện một giao dịch chuyển tiền đến địa chỉ được xác nhận (trong block) => địa chỉ sở hữu khoản output này => cộng vào số dư địa chỉ

- Xuất hiện một giao dịch chuyển tiền đi từ một địa chỉ được xác nhận (trong block) sử dụng một output trước đó đã cộng số dư cho địa chỉ => trừ vào số dư địa chỉ.

## Số dư hệ thống

Hệ thống quản lý một số lượng địa chỉ ít nhất bằng số lượng người sử dụng và các địa chỉ khác nếu cần. Số dư này ít nhất phải bằng tổng số dư tất cả các tài khoản của người dùng.

## Số dư tài khoản

Mỗi người dùng có số dư tài khoản ban đầu bằng 0. Ghi nhận lại các giao dịch trên ví:

* Nạp tiền vào tài khoản (người dùng nhận được tiền từ địa chỉ do hệ thống phát sinh)

* Rút tiền ra khỏi tài khoản (chuyển đến địa chỉ do người dùng chỉ định):

  - Địa chỉ rút nằm trong hệ thống => có thể cập nhật các số dư mà không cần chuyển thông tin giao dịch tới blockchain. Tuy nhiên vẫn có thể xử lý giống như ngoài hệ thống nhưng chuyển nội bộ sẽ nhanh hơn (không cần chờ blockchain xác nhận)

  - Địa chỉ rút nằm ngoài hệ thống (nằm trên hệ thống của nhóm khác) => đẩy thông tin giao dịch lên blockchain

Khi đang có giao dịch rút tiền đã được tạo thì số dư tài khoản bị tạm trừ (số dư khả dụng) để tránh việc chuyển tiền hai lần quá số dư tài khoản.

## Giải pháp kỹ thuật

Theo dõi các block mới được phát sinh (qua WebSocket API) để cộng/trừ số dư trên các địa chỉ hoặc tính lại (nên tìm cách tính hiệu quả) => tính lại số dư các địa chỉ và hệ thống