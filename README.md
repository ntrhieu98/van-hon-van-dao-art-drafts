# Hình chưa duyệt · Vạn Hồn Vấn Đạo

Repo riêng tư, giữ bản sao lưu của hình **chưa duyệt**. Hình đã duyệt nằm ở [repo catalog](https://github.com/ntrhieu98/van-hon-van-dao-story-catalog). Không chuyển repo này sang công khai.

Hình nằm trong các file zip ở mục Releases, không lưu trong git, để lịch sử không phình ra. Mỗi lần sao lưu là một bản phát hành mới, không ghi đè bản cũ.

## Khôi phục

Chạy ở thư mục gốc của repo catalog. Đường dẫn trong zip tính từ thư mục đó. `-n` không ghi đè tệp đang có.

```sh
gh release download drafts-2026-12-27 -R ntrhieu98/van-hon-van-dao-art-drafts -D tmp/drafts
gh release download drafts-2026-12-27-dot-1 -R ntrhieu98/van-hon-van-dao-art-drafts -D tmp/drafts
for f in tmp/drafts/*.zip; do unzip -n "$f"; done
```
