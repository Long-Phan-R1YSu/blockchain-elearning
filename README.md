# Blockchain E-Learning Platform

Nền tảng học tập và mô phỏng tương tác công nghệ Blockchain ngay trên trình duyệt, không cần cài đặt node.

Nội dung được xây dựng dựa trên giáo trình của TS. Nguyễn Hoài Đức (đã được tác giả cấp phép).

**Công nghệ:** React, TypeScript, Vite, Bun

## Phân hệ mô phỏng

| Phân hệ | Nội dung thực hành |
|---|---|
| Mật mã học và ví điện tử | Tạo cặp khóa, ký và xác thực giao dịch, xem số dư và lịch sử ví |
| Khối và hàm băm | Liên kết chuỗi qua Previous Hash, hiệu ứng tuyết lở, cây Merkle |
| Proof of Work | Đào khối tìm Nonce, đo ảnh hưởng của độ khó đến thời gian đào |
| Mạng P2P và Mempool | Hàng đợi giao dịch, đồng bộ giữa các node, xử lý phân nhánh (Fork) |

## Luồng hoạt động

```mermaid
graph LR
    A[Tạo ví] -->|Ký giao dịch| B[Mempool]
    B -->|Tính Merkle Root| C[Đào khối PoW]
    C -->|Nonce hợp lệ| D[Khối mới]
    D -->|Phát tán| E[Đồng thuận P2P]
    E -->|Liên kết Previous Hash| F[Chuỗi khối]
```

## Cài đặt

Yêu cầu: [Bun](https://bun.sh) (khuyên dùng) hoặc [Node.js](https://nodejs.org) 18 trở lên.

Tải mã nguồn (thay `<repository-url>` bằng đường dẫn repo):

```bash
git clone <repository-url> blockchain-elearning
cd blockchain-elearning
```

Chạy với Bun:

```bash
bun install
bun run dev
```

Hoặc với npm:

```bash
npm install
npm run dev
```

Mở trình duyệt tại `http://localhost:5173`.

## Cấu trúc thư mục

```text
blockchain-elearning/
├── public/                 # Tài nguyên tĩnh
├── src/                    # Giao diện và logic mô phỏng
├── scripts/                # Công cụ kiểm thử, tự động hóa
├── CONTENT_GUIDELINES.md   # Quy chuẩn biên soạn nội dung
├── index.html              # Entry point
├── package.json            # Thư viện và script
└── vite.config.ts          # Cấu hình Vite
```

## Bản quyền học thuật

Khung kiến thức, kịch bản mô phỏng và bài giảng dựa trên giáo trình của TS. Nguyễn Hoài Đức, được cấp phép cho mục đích phát triển nền tảng giáo dục.
