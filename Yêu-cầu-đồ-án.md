# Thông báo mục đích

KCoin được tạo ra với **mục đích học tập, nghiên cứu** phục vụ đồ án cuối kỳ môn học *CTT522 - Các công nghệ mới trong phát triển phần mềm*, không phục vụ thương mại hay triển khai thực tế.

# Ví tiền điện tử KCoin

Xây dựng ứng dụng cho phép người sử dụng kiểm tra thông tin **tiền ảo KCoin** (gọi tắt là tiền hoặc KCC hoặc ký hiệu Ꝁ) đang thuộc sở hữu của họ, thực hiện và kiểm tra kết quả thực hiện các giao dịch (transaction) chuyển tiền giữa các thành viên sở hữu.

## Các khái niệm

Dưới đây là các khái niệm cần nắm nếu bạn chưa có kinh nghiệm về cách hoạt động của các hệ thống tiền ảo:

### Blockchain

Thông tin sở hữu tiền được lưu trong các khối thông tin (block) được lưu thành chuỗi (chain/branch), bao gồm các giao dịch chuyển tiền giữa các địa chỉ (address). Blockchain thể hiện công khai các giao dịch chuyển tiền nhưng không gắn với thông tin sở hữu của bất cứ cá nhân nào, do đó đảm bảo tính bí mật của việc sở hữu KCoin. Cá nhân chứng minh sự sở hữu của họ thông qua  việc sở hữu khóa bí mật (private key) tương ứng địa chỉ nhận tiền.

### Block

Một khối bao gồm các giao dịch đã được xác nhận bằng công làm việc (proof-of-work - POW) thông qua việc tìm một chuỗi băm (hash) của khối thỏa mãn một điều kiện cho trước là nhỏ hơn một con số nào đó được cộng đồng thống nhất. Người tìm ra khối gọi gọi là thợ mỏ (miner) sử dụng năng lực tính toán của máy tính để tìm ra chuỗi băm được thưởng một khoản KCoin cho công làm việc. Khối thỏa mãn điều kiện sẽ được blockchain chấp nhận và đưa vào trong dữ liệu nối tiếp với khối trước đó thông qua việc tham chiếu đến chuỗi băm của khối đó, từ đó nối dài khối dữ liệu thành một chuỗi. Khối khởi đầu được tạo ra bởi tác giả của hệ thống gọi là Genesis block.

### Giao dịch

Các giao dịch được người sử dụng (bất kỳ ai) gửi lên blockchain nhằm thông báo việc thực hiện giao dịch bao gồm các khoản tiền đầu vào (inputs) và các khoản tiền đầu ra (output). Người gửi tiền phải chứng minh sự sở hữu của họ với các khoản tiền đầu vào bằng cách sử dụng khóa bí mật để ký trên giao dịch và blockchain hay miner hay bất kỳ ai có thể kiểm tra được sự sở hữu đó thông qua khóa công khai (public key) và địa chỉ. Việc thực hiện giao dịch sẽ tạo ra (các) khoản tiền đầu ra để sử dụng sau này. Một khoản đầu ra chỉ có thể được sử dụng **TOÀN BỘ MỘT LẦN**, do đó để chuyển một khoản tiền nhỏ hơn số tiền một khoản đầu vào thì cần thêm một địa chỉ nữa để nhận tiền thối, địa chỉ này thuộc sở hữu của người gửi tiền.

