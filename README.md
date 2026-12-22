# Collab

Canvas cục bộ chạy trên mã nguồn thật để Designer, team sản phẩm và AI coding agent đặt nhiều màn hình cạnh nhau, tương tác trực tiếp (**Navigate** / **Inspect** / **Edit**), ghim comment đúng vị trí và bàn giao chỉnh sửa UI trước khi ghép vào production.

Repo này chỉ chứa bản phát hành công khai. Mã nguồn nằm ở một repo riêng.

## Cài đặt

Cần **Node.js 22 trở lên**, trên macOS hoặc Linux.

```sh
curl -fsSL https://github.com/MakeIT-POD/collab-canvas/releases/latest/download/install.sh | sh
```

Lệnh cài đặt một dòng này sẽ:
- Cài bản phát hành đã đóng gói vào `~/.collab/`, tự kiểm tra toàn vẹn gói, Node `>=22`, giao diện Canvas, CLI và kết nối MCP trước khi kích hoạt (tự động quay lui nếu có lỗi).
- Tạo launcher ổn định tại `~/.collab/bin/collab`. Nếu `~/.collab/bin` chưa có trong `PATH`, thêm dòng sau vào `~/.zshrc` hoặc `~/.bashrc` rồi mở lại terminal:
  ```sh
  export PATH="$HOME/.collab/bin:$PATH"
  ```
- Tự động cài skill `collab` cho các coding agent trên máy (`~/.agents/skills/collab`, cùng `~/.claude/skills/collab` và `~/.cursor/skills/collab` nếu có).

Sau khi cài xong, mở một phiên agent mới rồi dùng:

- `/collab mở canvas`
- `/collab đưa screen Checkout lên canvas`
- `/collab kiểm tra các comment của tôi và update`
- `/collab update theo thay đổi mới`

### Cài bản cố định, kiểm SHA-256 hoặc cài thủ công

- **Ghim phiên bản cụ thể** (ví dụ `v0.11.2`):
  ```sh
  curl -fsSL https://github.com/MakeIT-POD/collab-canvas/releases/download/v0.11.2/install.sh | \
    COLLAB_INSTALL_SPEC=https://github.com/MakeIT-POD/collab-canvas/releases/download/v0.11.2/collab-canvas-cli.tgz sh
  ```
  Có thể truyền thêm `COLLAB_INSTALL_INTEGRITY=<sha256 từ tệp SHA256SUMS trên Releases>` để xác minh mã băm trước khi cài.
- **Máy không có `curl` hoặc cài offline:** tải `collab-canvas-cli.tgz` từ [trang Releases](https://github.com/MakeIT-POD/collab-canvas/releases/latest) rồi chạy:
  ```sh
  npm install --global --ignore-scripts ./collab-canvas-cli.tgz &&
    "$(npm prefix --global)/bin/collab" skill install
  ```

## Nhờ agent cài hộ

Dán nguyên khối dưới đây cho coding agent đang làm việc trong repo của bạn (Claude Code, Codex, Cursor, pi, Antigravity đều được):

```text
Bạn hãy cài Collab cho máy này và mở canvas cho repo đang làm việc. Làm đúng các bước, không tự mở rộng phạm vi.

1. Kiểm tra nền tảng và Node: `node --version`.
   Cần Node 22 trở lên, macOS hoặc Linux. Thiếu Node, Node cũ hơn 22, hoặc máy Windows thì dừng lại, báo tôi và đề xuất cách cài Node 22 — đừng tự cài.

2. Cài Collab bằng installer chính thức, không dùng sudo:
   curl -fsSL https://github.com/MakeIT-POD/collab-canvas/releases/latest/download/install.sh | sh
   Nếu không dùng được curl, báo lỗi mạng/công cụ và hỏi trước khi đổi sang cách cài thủ công.

3. Xác nhận: chạy `collab version` (hoặc `~/.collab/bin/collab version` nếu `~/.collab/bin` chưa nằm trong PATH). Kết quả phải có `ok: true` và phiên bản từ `0.11.2` trở lên.
   - Nếu `collab` chưa có trên PATH hoặc bị bản cũ che, báo rõ dòng `export PATH="$HOME/.collab/bin:$PATH"` cần thêm vào shell profile — không tự ý sửa shell profile nếu không cần.
   - Nếu skill chưa đồng bộ, chạy `collab skill install` và kiểm `ok: true`.

4. Mở canvas ở thư mục gốc repo: `collab open` (hoặc `~/.collab/bin/collab open`).
   - Gửi tôi `url` dạng link bấm được.
   - `started: false` nghĩa là canvas đã chạy sẵn — vẫn dùng `url` đó.

5. Ranh giới: không sửa source, không commit, không đẩy gì lên mạng. `.collab/` là dữ liệu chạy của canvas, không commit.

6. Báo lại: version đã cài, link canvas, ghi chú PATH (nếu có) và lỗi nào đã gặp kèm nguyên nhân đã xác định.
```

Cài xong, skill nằm ở `~/.agents/skills/collab/SKILL.md` (và `~/.claude/skills/collab`, `~/.cursor/skills/collab` khi dùng các công cụ tương ứng). Các lần sau chỉ cần gọi `/collab` hoặc nhờ agent cập nhật Collab.

## Chạy canvas

Trong thư mục dự án:

```sh
collab open
```

Lệnh bật canvas chạy nền (mặc định `http://127.0.0.1:4310`, tự chọn cổng trống nếu bận) và in ra đường dẫn. Dữ liệu canvas nằm trong `.collab/` của dự án và được tự thêm vào `.gitignore`. Đóng canvas bằng:

```sh
collab stop
```

## Cập nhật

```sh
collab upgrade
```

Lệnh này tự tải bản phát hành mới nhất, cập nhật skill và chuyển các Canvas đang chạy sang phiên bản mới an toàn (tự quay lui nếu có lỗi).

Muốn ghim một phiên bản cụ thể:

```sh
collab upgrade --from https://github.com/MakeIT-POD/collab-canvas/releases/download/v0.11.2/collab-canvas-cli.tgz
```

Nếu đang nâng cấp từ `0.10.0` và có dữ liệu Canvas đang dùng, hãy sao lưu thư mục `.collab/` trước và xem thêm `UPGRADE-PROMPT.md` trong [trang Releases](https://github.com/MakeIT-POD/collab-canvas/releases/latest).

## Kết nối qua MCP (tùy chọn)

Skill Collab làm việc trực tiếp qua CLI nên không bắt buộc cấu hình MCP. Với công cụ chỉ kết nối qua MCP stdio, thêm:

```json
{
  "mcpServers": {
    "collab": { "command": "collab", "args": ["mcp"] }
  }
}
```

## Giấy phép

PolyForm Shield 1.0.0: dùng, sửa và chia sẻ lại đều được, miễn không dùng để làm sản phẩm cạnh tranh với Collab. Toàn văn ở [LICENSE.md](LICENSE.md). Giao diện Canvas có kèm các thư viện mã nguồn mở; thông báo của chúng nằm trong tệp `THIRD-PARTY-NOTICES.md` bên trong gói phát hành.
