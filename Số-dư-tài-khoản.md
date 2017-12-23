# Số dư tài khoản

Một người dùng có thể sở hữu nhiều địa chỉ khác nhau (private key, public key, address) do số dư tài khoản của người dùng được tính bằng **tổng số dư trên các địa chỉ** mà người đó sở hữu.

## Số dư địa chỉ

Blockchain không lưu trữ số dư của một địa chỉ mà chỉ ghi nhận các giao dịch chuyển tiền đến địa chỉ thông qua transaction output dạng `ADD [địa chỉ]`. Do đó:

- Xuất hiện một giao dịch chuyển tiền đến địa chỉ được xác nhận (trong block) => địa chỉ sở hữu khoản output này => cộng vào số dư địa chỉ

- Xuất hiện một giao dịch chuyển tiền đi từ một địa chỉ được xác nhận (trong block) sử dụng một output trước đó đã cộng số dư cho địa chỉ => trừ vào số dư địa chỉ.

## Giải pháp kỹ thuật

Theo dõi các block mới được phát sinh (qua WebSocket API) để cộng/trừ số dư trên các địa chỉ hoặc tính lại (nên tìm cách tính hiệu quả) => cộng trừ hoặc tính lại số dư tài khoản của một người dùng hoặc chỉ cộng lại trên UI tổng tiền trên các địa chỉ.

Thông tin trên block là không thể thay đổi về mặt hoạt động nghĩa là một khi giao dịch đã được xác nhận sẽ không có thao tác hoàn tác hay xóa đi do đó có thể thực hiện việc cộng/trừ từ số dư trước đó, tuy nhiên vẫn nên theo dõi để tránh trường hợp không nhận được thông tin block mới hoặc mạng có vấn đề dẫn đến hụt thông tin về các block => số dư không chính xác => các thao tác chuyển tiền sau này có thể gặp lỗi.