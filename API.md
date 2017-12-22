# URL

KCoin blockchain API (bao gồm REST và WebSocket) hoạt động tại địa chỉ [https://api.kcoin.club](https://api.kcoin.club) với mã nguồn được công khai trong git repository này do đó có thể tham khảo trực tiếp mã nguồn để nắm rõ hơn cách hoạt động API được viết bằng Node.js, Restify và Knex.js với cơ sở dữ liệu PostgreSQL. API được cài đặt *công khai* và *KHÔNG* sử dụng bất kỳ phương thức xác thực web nào ngoài giao thức kiểm tra sự thỏa mãn dữ liệu cụ thể là transaction được gửi vào blockchain.

# REST

Sử dụng JSON để gửi (với POST request) và JSON để trả kết quả. Ví dụ: [https://api.kcoin.club/blocks](https://api.kcoin.club/blocks)

## GET /blocks

Danh sách các block và transaction tương ứng trong từng block đã được lưu trữ thỏa mãn proof-of-work đươc sắp xếp từ block cũ nhất (Genesis block) tới block mới nhất. 

Tham số phân trang:

* `limit` số lượng block trả về (tối đa 100 blocks/request)

* `offset` vị trí bắt đầu (từ 0)

Số lượng tất cả các block đang có trả về thông qua header `x-total-count`

```
[
  {
    "hash":"000cb3285f2234526945936f330a45d9e3520735339011feb74a26f48a1f0426",
    "nonce":20273,
    "version":1,
    "timestamp":1513729801,
    "difficulty":3,
    "transactions":[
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
    ],
    "transactionsHash":"899d3f6d56fb16f3f7fd3e2608fa1fce1099f93398b93afcc0cd227effff983b",
    "previousBlockHash":"0000000000000000000000000000000000000000000000000000000000000000"
  },
  {
    "hash":"000ffc05a98493f3c6d75db24b68e532bfd3495138b01a1c477990d93a23c2e7",
    "nonce":70,
    "version":1,
    "timestamp":1513730300,
    "difficulty":3,
    "transactions":[
      {
        "hash":"77287f9551f82026632facef34aefd61d674bf3b0259a68458c7ed71836cd57f",
        "inputs":[
          {
            "unlockScript":"DATETIME Wed Dec 20 2017 00:38:20 GMT+0000 (UTC)",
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
    ],
    "transactionsHash":"77287f9551f82026632facef34aefd61d674bf3b0259a68458c7ed71836cd57f",
    "previousBlockHash":"000cb3285f2234526945936f330a45d9e3520735339011feb74a26f48a1f0426"
  },
  {
    "hash":"000efc3c52a89da3c25dbcde5c8efe6e8cc92654e94416b999b7982f2e5e5be9",
    "nonce":1844,
    "version":1,
    "timestamp":1513730602,
    "difficulty":3,
    "transactions":[
      {
        "hash":"a5f8aa9c10ff0ff5efedc714a5a92eca4f15064a2d612b5a5f8205f360bf9d97",
        "inputs":[
          {
            "unlockScript":"DATETIME Wed Dec 20 2017 00:43:22 GMT+0000 (UTC)",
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
    ],
    "transactionsHash":"a5f8aa9c10ff0ff5efedc714a5a92eca4f15064a2d612b5a5f8205f360bf9d97",
    "previousBlockHash":"000ffc05a98493f3c6d75db24b68e532bfd3495138b01a1c477990d93a23c2e7"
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