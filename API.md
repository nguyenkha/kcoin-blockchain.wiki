# URL

KCoin blockchain API (bao gồm REST và WebSocket) hoạt động tại địa chỉ [https://api.kcoin.club](https://api.kcoin.club) với mã nguồn được công khai trong git repository này do đó có thể tham khảo trực tiếp mã nguồn để nắm rõ hơn cách hoạt động API được viết bằng Node.js, Restify và Knex.js với cơ sở dữ liệu PostgreSQL. API được cài đặt *công khai* và *KHÔNG* sử dụng bất kỳ phương thức xác thực web nào ngoài giao thức kiểm tra sự thỏa mãn dữ liệu cụ thể là transaction được gửi vào blockchain.

# REST

Sử dụng JSON để gửi (với POST request) và JSON để trả kết quả. Ví dụ: [https://api.kcoin.club/blocks](https://api.kcoin.club/blocks)

## GET /blocks

Danh sách các block và transaction tương ứng trong từng block đã được lưu trữ thỏa mãn proof-of-work đươc sắp xếp từ block cũ nhất (Genesis block) tới block mới nhất. 

Tham số phân trang:

* `limit` số lượng block trả về (tối đa 100 blocks/request). Mặc định `100`.

* `offset` vị trí bắt đầu (từ 0). Mặc định `0`.

* `order` sắp xếp tăng hay giảm (0 - cũ => mới), (-1 - mới => cũ). Mặc định `0`

Số lượng tất cả các block đang có trả về thông qua header `x-total-count`

```
[
  {
    "hash":"00078d1d27cae93b09f1a2769d6ab4008c8db812141ac574970d28604f9ff484",
    "nonce":2553,
    "version":1,
    "timestamp":1513958085,
    "difficulty":3,
    "transactions":[
      {
        "hash":"ce91809664e549f740c38fc6d5364511269a81e589fdcd640eefa652054bf76c",
        "inputs":[
          {
            "unlockScript":"KCOIN BLOCKCHAIN BY KHA DO @ QUOINE JP DEC 2017",
            "referencedOutputHash":"0000000000000000000000000000000000000000000000000000000000000000",
            "referencedOutputIndex":-1
          }
        ],
        "outputs":[
          {
            "value":281190,
            "lockScript":"ADD aa5f720c8080d81b9bd9781bf85c38c4d24cc010d0536e667f169ac8a5eb72d0"
          }
        ],
        "version":1
      }
    ],
    "transactionsHash":"ce91809664e549f740c38fc6d5364511269a81e589fdcd640eefa652054bf76c",
    "previousBlockHash":"0000000000000000000000000000000000000000000000000000000000000000"
  },
  {
    "hash":"000023a2169f138d095294b7c23df837a1f1059b1ae338b5287316f16d64307f",
    "nonce":1556,
    "version":1,
    "timestamp":1513958560,
    "difficulty":3,
    "transactions":[
      {
        "hash":"2a68277346418c850a2fcbcfc059d486222689fab237f1b20fe20c8b41a84d9b",
        "inputs":[
          {
            "unlockScript":"DATETIME Fri Dec 22 2017 16:02:40 GMT+0000 (UTC)",
            "referencedOutputHash":"0000000000000000000000000000000000000000000000000000000000000000",
            "referencedOutputIndex":-1
          }
        ],
        "outputs":[
          {
            "value":281190,
            "lockScript":"ADD aa5f720c8080d81b9bd9781bf85c38c4d24cc010d0536e667f169ac8a5eb72d0"
          }
        ],
        "version":1
      }
    ],
    "transactionsHash":"2a68277346418c850a2fcbcfc059d486222689fab237f1b20fe20c8b41a84d9b",
    "previousBlockHash":"00078d1d27cae93b09f1a2769d6ab4008c8db812141ac574970d28604f9ff484"
  },
  {
    "hash":"0008f27b6f986dfa58760e4e5d1190031074059c5fc427e0edd202080725f022",
    "nonce":4595,
    "version":1,
    "timestamp":1513959176,
    "difficulty":3,
    "transactions":[
      {
        "hash":"4225e689306c6f2f7681b71e33d9c3f27ef30d51ab87949fb91220783f97d4d4",
        "inputs":[
          {
            "unlockScript":"DATETIME Fri Dec 22 2017 16:12:56 GMT+0000 (UTC)",
            "referencedOutputHash":"0000000000000000000000000000000000000000000000000000000000000000",
            "referencedOutputIndex":-1
          }
        ],
        "outputs":[
          {
            "value":281190,
            "lockScript":"ADD aa5f720c8080d81b9bd9781bf85c38c4d24cc010d0536e667f169ac8a5eb72d0"
          }
        ],
        "version":1
      }
    ],
    "transactionsHash":"4225e689306c6f2f7681b71e33d9c3f27ef30d51ab87949fb91220783f97d4d4",
    "previousBlockHash":"000023a2169f138d095294b7c23df837a1f1059b1ae338b5287316f16d64307f"
  }
]
```

## GET /blocks/:hash

Thông tin một block theo hash

## GET /blocks/:height

Thông tin một block theo số thứ tự bắt đầu là 0 với Genesis block, theo sau là 1, 2, 3...

## GET /transactions/:hash

Thông tin về một transaction bất kỳ (đã confirm hoặc chưa confirm) với định danh là giá trị băm. Ví dụ với transaction nhận tiền thưởng trong Genesis block.

```
{
  "hash":"899d3f6d56fb16f3f7fd3e2608fa1fce1099f93398b93afcc0cd227effff983b",
  "inputs":[
    {
      "unlockScript":"KCOIN BLOCKCHAIN BY KHA DO @ JAPAN DEC 2017",
      "referencedOutputHash":"00000000000000000000000000000000",
      "referencedOutputIndex":-1
    }
  ],
  "outputs":[
    {
      "value":281190,
      "lockScript":"ADD e813260dc0015f9bc91abd9fc3e3bd1e3120d9540d70df3b512a3ce89cefb4f3"
    }
  ],
  "version":1
}
```

## GET /unconfirmed-transactions

Danh sách các giao dịch đang chờ xác nhận

## POST /transactions

Gửi thông tin tạo một giao dịch mới

## GET /info

Thông về độ khó của hash và thưởng cho một block đào được

## GET /generate-address

Tạo một địa chỉ mới tương ứng với cặp private/public key. Tuy nhiên nên sử dụng hàm tạo offline, không cần thiết phải sử dụng API này. Các địa chỉ được tạo ra ngẫu nhiên theo thời điểm và **KHÔNG ĐƯỢC** lưu trữ trên blockchain do đó nếu muốn sử dùng cần phải lưu lại vì không thể tìm lại được sau này

# WebSocket

Dữ liệu WebSocket được gửi đi khi có block hoặc transaction mới dạng JSON với `type` là `block` hoặc `transaction` với định dạng giống như REST API. Do đó chỉ cần đồng bộ thông tin block, transaction một lần bằng REST API, sau đó cập nhật bằng WebSocket API. Ví dụ:

```
{
  "type": "block",
  "data": {...}
}
```