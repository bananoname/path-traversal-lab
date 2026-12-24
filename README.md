# Path Traversal Lab

Lab Flask về **Path Traversal / LFI**: trang web đọc file theo tên do người dùng gửi lên. Dockerfile gốc của OWASP SKF.

| File | Nội dung |
|---|---|
| `LFI.py.bk` | Bản **có lỗ hổng**, mở thẳng file theo tham số `filename` |
| `LFI.py` | Bản đã giới hạn trong thư mục `text/` |

> `LFI.py` hiện chưa chạy được: dòng import đầu tiên ghi thiếu chữ, `abor` thay vì `abort`.

## Chạy bản có lỗ hổng

```bash
cp LFI.py.bk LFI.py
docker compose up --build
```

Mở http://localhost:5000.

Không dùng Docker: các thư viện trong `requirements.txt` khá cũ (Flask 0.10.1), cần một bản Python 3 đời cũ.

```bash
virtualenv -p python3 venv
source venv/bin/activate
pip install -r requirements.txt
python LFI.py
```

> Chỉ chạy trong môi trường lab: Flask bật chế độ debug và lắng nghe trên mọi địa chỉ.
