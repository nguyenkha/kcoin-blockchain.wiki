> Thông báo từ chối trách nhiệm: KCoin được tạo ra với **mục đích học tập, nghiên cứu** phục vụ đồ án cuối kỳ môn học *CTT522 - Các công nghệ mới trong phát triển phần mềm*, không phục vụ thương mại hay triển khai thực tế. Tham khảo giao thức hoạt động của Bitcoin và đơn giản hóa (chỉ hỗ trợ một nhánh duy nhất, bỏ qua sự nhất quán do chỉ sử dụng một miner) nhằm dễ tiếp cận.

# Ví tiền điện tử KCoin

Xây dựng ứng dụng cho phép người sử dụng kiểm tra thông tin **tiền ảo KCoin** (gọi tắt là tiền hoặc KCC hoặc ký hiệu Ꝁ) đang thuộc sở hữu của họ, thực hiện và kiểm tra kết quả thực hiện các giao dịch (transaction) chuyển tiền giữa các thành viên sở hữu.

## Các khái niệm

Dưới đây là các khái niệm cần nắm nếu bạn chưa có kinh nghiệm về cách hoạt động của các hệ thống tiền ảo:

### Blockchain

Thông tin sở hữu tiền được lưu trong các khối thông tin (block) được lưu thành chuỗi (chain/branch), bao gồm các giao dịch chuyển tiền giữa các địa chỉ (address). Blockchain thể hiện công khai các giao dịch chuyển tiền nhưng không gắn với thông tin sở hữu của bất cứ cá nhân nào, do đó đảm bảo tính bí mật của việc sở hữu KCoin. Cá nhân chứng minh sự sở hữu của họ thông qua  việc sở hữu khóa bí mật (private key) tương ứng địa chỉ nhận tiền.

### Block

Một khối bao gồm các giao dịch đã được xác nhận bằng công làm việc (proof-of-work - POW) thông qua việc tìm một chuỗi băm (hash) của khối thỏa mãn một điều kiện cho trước là nhỏ hơn một con số nào đó được cộng đồng thống nhất. Người tìm ra khối gọi gọi là thợ mỏ (miner) sử dụng năng lực tính toán của máy tính để tìm ra chuỗi băm được thưởng một khoản KCoin cho công làm việc. Khối thỏa mãn điều kiện sẽ được blockchain chấp nhận và đưa vào trong dữ liệu nối tiếp với khối trước đó thông qua việc tham chiếu đến chuỗi băm của khối đó, từ đó nối dài khối dữ liệu thành một chuỗi. Khối khởi đầu được tạo ra bởi tác giả của hệ thống gọi là Genesis block. Thời gian trung bình để tạo một khối mới khoảng 10-12 phút với tối đa 50 giao dịch trong một khối (bao gồm cả giao dịch thưởng tiền đào).

```
Genesis block (prev block: 0, hash: 123) <- Block 1 (prev block: 123, hash: 456) <- Block 2 (prev block 456, hash: 789)
```

### Giao dịch

Các giao dịch được người sử dụng (bất kỳ ai) gửi lên blockchain nhằm thông báo việc thực hiện giao dịch bao gồm các khoản tiền đầu vào (inputs) và các khoản tiền đầu ra (output). Người gửi tiền phải chứng minh sự sở hữu của họ với các khoản tiền đầu vào bằng cách sử dụng khóa bí mật để ký trên giao dịch và blockchain hay miner hay bất kỳ ai có thể kiểm tra được sự sở hữu đó thông qua khóa công khai (public key) và địa chỉ. Việc thực hiện giao dịch sẽ tạo ra (các) khoản tiền đầu ra để sử dụng sau này. Một khoản đầu ra chỉ có thể được sử dụng **TOÀN BỘ MỘT LẦN**, do đó để chuyển một khoản tiền nhỏ hơn số tiền một khoản đầu vào thì cần thêm một địa chỉ nữa để nhận tiền thối, địa chỉ này thuộc sở hữu của người gửi tiền.

Ngoài các giao dịch không hợp lệ (không đúng định dạng, không thỏa mãn điều kiện sở hữu) không được chấp nhận các giao dịch lưu trên blockchain được chia thành 2 nhóm: giao dịch đang chờ xác nhận (unconfirmed transaction) được đặt vào khu chờ (pool) và giao dịch đã được xác nhận (confirmed transaction) được đặt trong. Lưu ý: Blockchain KHÔNG THỂ kiểm tra `lockScript` cũng như địa chỉ có tồn tại hay không.

### Băm

KCoin sử dụng thuật toán băm **SHA256** trong toàn bộ hệ thống `hash(data)`. Dữ liệu đầu vào được chuyển thành một chuỗi 256 bit. Ví dụ:

```
hash("Hom nay la thu tu")
```

có kết quả là `5d453a6ad40c6357ac0f27aa52d76566591e9091c86803ba4e3e46d1fa01d8eb`

Các giao dịch được định danh bằng giá trị băm tương ứng với nội dung giao dịch, các khối được định danh tương tự với nội dung của khối được băm (bao gồm tất cả các giao dịch trong đó). Do đó chỉ cần một giao dịch có một sự thay đổi nhỏ, chuỗi băm sẽ thay đổi và khối có thể trở nên không hợp lệ, các giao dịch trong đó không được cộng đồng xác nhận.

## Yêu cầu đồ án

* **Quản lý người dùng**: Đăng ký, đăng nhập, đăng xuất, quên mật khẩu (có xác thực email). Nâng cao: 2FA bằng SMS hoặc Google Authenticator.

* **Quản lý tài khoản**: Người dùng thấy được số dư thực tế và số dư khả dụng. Mỗi tài khoản được cấp một địa chỉ để nhận tiền, người dùng thấy được địa chỉ nhưng KHÔNG được thấy public key và private key của địa chỉ, danh sách này do hệ thống của bạn tự quản lý và phải được bảo mật hợp lý => mất thông tin => sập sàn/ví.

* **Nạp tiền vào tài khoản**: Người sử dụng dùng địa chỉ được phát sinh để nhận tiền từ các nguồn khác thông qua blockchain. Khi giao dịch nhận được tiền được xác nhận trên blockchain (có trong block), tiền được cộng vào số dư tài khoản của người sử dụng.

* **Rút tiền ra khỏi tài khoản**: Người dùng sử dụng các khoản đang có trong các địa chỉ để chuyển tiền cho một địa chỉ khác. Nâng cao: Hỗ trợ 2FA khi gửi tiền đi.

* **Xem danh sách/chi tiết các giao dịch trên tài khoản (có phân trang)**: Nạp tiền & rút tiền hoặc các loại giao dịch khác (nếu có)

* **Đồng bộ thông tin với blockchain**: Sử dụng REST API và WebSocket API của blockchain để nhận thông tin về các khối đã có, các giao dịch đang chờ, các khối giao dịch mới phát sinh... từ đó xác định chính xác số tiền người dùng đang có trong ví. Thông tin này được đồng bộ thông qua blockchain do đó gửi/nhận tiền giữa toàn bộ sinh viên trong lớp (thực tế là bất kỳ ai).

