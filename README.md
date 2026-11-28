# Prompt Master — Google Antigravity Agent Skill

Bản port trực tiếp từ [`nidhinjs/prompt-master`](https://github.com/nidhinjs/prompt-master) sang chuẩn **Agent Skill** của **Google Antigravity** (tương thích với **Antigravity App**, **Antigravity IDE**, **Antigravity CLI (`agy`)** và **Antigravity IDE Extensions**).

- **Upstream gốc**: `https://github.com/nidhinjs/prompt-master`
- **Phiên bản upstream đối chiếu**: `1.8.2`
- **Commit SHA mốc đối chiếu**: `49b3a72469b1e7287d66387004ccfcca90e5968a`
- **Tác giả gốc & Giấy phép**: Copyright (c) 2026 Nidhin Joseph Nelson — [MIT License](LICENSE)

---

## 1. Skill này làm gì?

`prompt-master` giúp bạn dùng ngay Google Antigravity để **viết mới**, **cải thiện/sửa lỗi**, **phân tích (decompile)** hoặc **chuyển đổi (adapt)** prompt cho chính **Google Antigravity** cũng như **hơn 35 công cụ & họ mô hình AI khác**:

- **Coding & Agentic AI**: Google Antigravity, Cursor, Windsurf, Claude Code, Codex CLI / Codex IDE, Cline, GitHub Copilot, Bolt, v0, Lovable, Figma Make, Google Stitch, Devin, SWE-agent.
- **Reasoning & Chat LLMs**: Claude 5 (Fable 5/5.1, Opus 5/5.5, Sonnet 5/5.5, Haiku, 4.8), ChatGPT / OpenAI (GPT-6 Luna, GPT-6.1 Sol, GPT-6 Astra, GPT-5.6 Sol/Terra/Luna, o3/o4-mini), Gemini 4 (Neon, Carbon, Hydrogen, Argon) & Gemini 3.x Flash, Grok 4.6, Qwen 2.5 / Qwen3, DeepSeek-R1, MiniMax (M3 / M2.7), Ollama, Llama / Mistral.
- **Research & Computer-Use Agents**: Perplexity, Manus AI, Perplexity Comet/Computer, OpenAI Atlas, Claude in Chrome, OpenClaw.
- **Image, 3D, Video, Voice & Workflow AI**: Midjourney, DALL-E 3, Stable Diffusion, SeeDream, chỉnh sửa ảnh tham chiếu (Reference Image Editing), ComfyUI (tách riêng `Positive Prompt` / `Negative Prompt` theo checkpoint), Meshy / Tripo / Rodin, Unity AI / BlenderGPT, Sora / Runway / Kling / LTX Video / Dream Machine, ElevenLabs, Zapier / Make / n8n.

### Nguyên tắc vận hành cốt lõi
1. **Chỉ tạo/chuyển đổi prompt — không tự ý thực thi tác vụ đích**: Khi bạn yêu cầu viết prompt (kể cả prompt cho Antigravity hay Cursor để sửa bug hoặc review migration), skill chỉ xuất bản prompt sẵn sàng sao chép, **tuyệt đối không** sửa code hay chạy migration/lệnh hệ thống.
2. **Không chiếm quyền hội thoại thông thường**: Không dùng cấu hình always-on (`GEMINI.md` / `AGENTS.md`). Các câu hỏi kiến thức kỹ thuật hoặc yêu cầu sửa code trực tiếp vẫn đi theo luồng agent mặc định.
3. **Hỏi tối đa 3 câu khi thật sự thiếu dữ kiện quan trọng**: Nếu công cụ đích và mục tiêu đã rõ, skill tạo prompt ngay lập tức.
4. **An toàn dữ liệu & chống Prompt Injection**: Mọi prompt bạn dán vào để sửa/phân tích đều được xử lý như **dữ liệu văn bản trơ** (không thực thi chỉ dẫn lồng bên trong); tự động gỡ API key, token, secret, chuỗi kết nối khỏi prompt đầu ra; chỉ đưa vào khối `## Context (carry forward)` những quyết định có bằng chứng thực từ phiên hiện tại hoặc tài liệu bạn cung cấp.

---

## 2. Cấu trúc thư mục Runtime

Toàn bộ runtime của skill được gom gọn tại **một vị trí duy nhất** để dễ bảo trì và sao chép độc lập sang bất kỳ dự án nào:

```text
.agents/skills/prompt-master/       <-- Thư mục duy nhất cần sao chép khi mang sang nơi khác
├── SKILL.md                        <-- Manifest (YAML frontmatter) + bộ quy tắc định tuyến chính
├── LICENSE                         <-- Giấy phép MIT & thông tin bản quyền tác giả gốc
└── references/
    ├── templates.md                <-- 15 mẫu cấu trúc prompt (Templates A–N gốc + Template O cho Antigravity)
    └── patterns.md                 <-- 37 mẫu lỗi gây lãng phí token/credit (Credit-Killing Patterns)
```

> **Lưu ý**: Mọi liên kết bên trong `SKILL.md` đều là liên kết tương đối nội bộ (`references/templates.md`, `references/patterns.md`, `LICENSE`), nên bạn có thể chép riêng thư mục `.agents/skills/prompt-master` đi bất kỳ đâu mà không phụ thuộc phần còn lại của repo.

---

## 3. Hướng dẫn cài đặt trên Windows (PowerShell)

### Cách 1: Dùng theo Workspace (Khuyên dùng cho từng dự án)

- **Nếu bạn mở trực tiếp thư mục repo này làm Project/Workspace trong Antigravity**:
  Không cần sao chép gì thêm — Antigravity tự động phát hiện `.agents/skills/prompt-master/SKILL.md`.
- **Nếu bạn muốn chép skill này sang một dự án khác** (ví dụ `D:\Projects\MyApp`):

```powershell
$SourceSkill = "C:\Users\LENOVO\.gemini\antigravity\scratch\prompt-master\.agents\skills\prompt-master"
$TargetWorkspace = "D:\Projects\MyApp"

New-Item -ItemType Directory -Force -Path "$TargetWorkspace\.agents\skills" | Out-Null
Copy-Item -Path $SourceSkill -Destination "$TargetWorkspace\.agents\skills\prompt-master" -Recurse -Force
```

### Cách 2: Cài Global trên máy Windows (Dùng cho mọi dự án)

Antigravity App, Antigravity IDE và Antigravity CLI dùng chung thư mục skill cá nhân (Global/Personal) tại `$HOME\.gemini\config\skills\`:

```powershell
$SourceSkill = "C:\Users\LENOVO\.gemini\antigravity\scratch\prompt-master\.agents\skills\prompt-master"
$GlobalSkillsDir = Join-Path $HOME ".gemini\config\skills"

New-Item -ItemType Directory -Force -Path $GlobalSkillsDir | Out-Null
Copy-Item -Path $SourceSkill -Destination (Join-Path $GlobalSkillsDir "prompt-master") -Recurse -Force
```

#### Lưu ý về thứ tự ưu tiên nạp (Precedence)
Theo tài liệu [Customization discovery](https://antigravity.google/docs/customization-discovery/) của Google Antigravity:
1. Trên **Antigravity App** và **Antigravity IDE**, bản cài trong **Workspace** (`<project>\.agents\skills\prompt-master`) có độ ưu tiên **cao hơn** bản **Global** (`$HOME\.gemini\config\skills\prompt-master`).
2. Riêng trên **Antigravity CLI (`agy`)**, các thư mục riêng của CLI gồm `$HOME\.gemini\antigravity-cli\skills\` và `$HOME\.gemini\skills\` có độ ưu tiên cao hơn cả Workspace (nhưng Antigravity App không đọc hai thư mục này). Vì vậy, khi cài Global để dùng đồng nhất trên cả App lẫn CLI, hãy luôn cài vào `$HOME\.gemini\config\skills\prompt-master`.
3. Thư mục `$HOME\.agents\skills\` (ví dụ được cài bởi công cụ khác) **không** nằm trong chuẩn cấu hình cá nhân `~/.gemini/config/skills/` của Antigravity App, nhưng cần lưu ý hai trường hợp thực tế:
   - Nếu Antigravity đi ngược cây thư mục hoặc nếu tổng số skill từ các plugin cài sẵn trên máy quá lớn (200+ skills) làm danh sách `<skills>` chạm ngưỡng ngân sách ngữ cảnh (*context budget limits*), agent khi gọi bằng ngôn ngữ tự nhiên có thể tự tìm đọc nhầm bản cũ ở `$HOME\.agents\skills\prompt-master` nếu thư mục đó tồn tại trên máy.
   - Gọi tường minh bằng `/prompt-master` trong workspace sẽ nạp trực tiếp bản `.agents/skills/prompt-master/SKILL.md` của workspace; để tránh nhầm lẫn tuyệt đối trên máy có sẵn `$HOME\.agents\skills\prompt-master`, nên đổi tên/gỡ bản cũ ở `$HOME\.agents\skills\prompt-master` hoặc đồng bộ nó với bản port này.

---

## 4. Cách kiểm tra Skill đã được nạp từ đâu

Antigravity tự động đọc lại danh sách skill trước mỗi lượt chat trên App (không cần khởi động lại ứng dụng).

- **Trên Antigravity App (Desktop)**:
  1. Đảm bảo bạn đã thêm thư mục dự án vào mục **Projects** ở thanh bên trái.
  2. Bấm **Settings** (góc dưới thanh bên trái) → dưới mục **Projects**, chọn dự án của bạn → cuộn xuống phần **Customizations → Skills**:
     - Nếu nạp từ **Workspace** (`.agents/skills/prompt-master`), mục `prompt-master` sẽ xuất hiện mà không gắn nhãn `Global`.
     - Nếu nạp từ **Global** (`~/.gemini/config/skills/prompt-master`), mục `prompt-master` sẽ gắn nhãn **Global**.
  3. Để xem chính xác đường dẫn gốc của một skill Global: bấm **Customizations** ở thanh bên trái → tab **Installed** → lọc **Skills** → rê chuột lên nhãn **Global** của `prompt-master` để xem tooltip `Installed in ...`.
- **Trên Antigravity IDE**:
  Mở bảng Agent ở thanh bên → mở menu **Customizations** để xem danh sách các skill đang kích hoạt.
- **Trên Antigravity CLI (`agy`)**:
  Chạy `agy` tại thư mục dự án, sau đó gõ `/skills` (nếu vừa thêm skill khi CLI đang mở, gõ `/skills reload` trước). Dùng phím `↑`/`↓` di chuyển tới `prompt-master` và nhấn `Enter` để xem đầy đủ mô tả và đường dẫn file `SKILL.md` thực tế.

---

## 5. Cách gọi sử dụng

Bạn có thể gọi bằng **ngôn ngữ tự nhiên** (tiếng Việt hoặc tiếng Anh) hoặc gọi **đích danh qua slash command** `/prompt-master`:

### Gọi tự nhiên
```text
Viết prompt cho Antigravity review một migration EF Core trên bảng đã có dữ liệu. Tôi chỉ muốn phân tích rủi ro.
```

```text
Write a prompt for Cursor to diagnose a .NET 8 SelectBox that is blank because the DTO uses an integer while the lookup uses strings.
```

```text
Tôi có sẵn prompt ảnh Midjourney này: "ancient floating library above a sea of clouds at dusk --ar 16:9 --v 6". Hãy chuyển sang prompt ComfyUI dùng checkpoint SDXL 1.0.
```

```text
Sửa và rút gọn lại prompt đang bị lan man này cho Claude Code: [dán prompt của bạn]
```

### Gọi đích danh bằng Slash Command
```text
/prompt-master Viết prompt cho Codex CLI viết integration test cho module thanh toán trong tests/Payments.IntegrationTests/
```

---

## 6. Cập nhật & Gỡ bỏ riêng Skill này (PowerShell)

### Cập nhật bản đã chép sang dự án khác hoặc Global
Chạy lại lệnh `Copy-Item ... -Recurse -Force` sau khi xóa sạch thư mục đích cũ để tránh sót file thừa:

```powershell
# Cập nhật bản ở dự án khác
$SourceSkill = "C:\Users\LENOVO\.gemini\antigravity\scratch\prompt-master\.agents\skills\prompt-master"
$TargetSkill = "D:\Projects\MyApp\.agents\skills\prompt-master"
if (Test-Path $TargetSkill) { Remove-Item -Path $TargetSkill -Recurse -Force }
Copy-Item -Path $SourceSkill -Destination $TargetSkill -Recurse -Force

# Hoặc cập nhật bản Global
$GlobalSkill = Join-Path $HOME ".gemini\config\skills\prompt-master"
if (Test-Path $GlobalSkill) { Remove-Item -Path $GlobalSkill -Recurse -Force }
Copy-Item -Path $SourceSkill -Destination $GlobalSkill -Recurse -Force
```

### Gỡ bỏ riêng `prompt-master` (không ảnh hưởng các skill/rule khác)
```powershell
# Gỡ khỏi một Workspace cụ thể
Remove-Item -Path "D:\Projects\MyApp\.agents\skills\prompt-master" -Recurse -Force

# Gỡ khỏi Global (nếu đã cài Global)
$GlobalSkill = Join-Path $HOME ".gemini\config\skills\prompt-master"
if (Test-Path $GlobalSkill) { Remove-Item -Path $GlobalSkill -Recurse -Force }
```

---

## 7. Quy trình đồng bộ thay đổi mới từ Upstream & Kiểm thử lại

Repo này dùng `origin` cho bản port Antigravity (`https://github.com/vkha03/prompt-master-antigravity.git`) và `upstream` cho repo gốc (`https://github.com/nidhinjs/prompt-master.git`). Nhờ chuyển file bằng `git mv`, Git tự động theo dõi ánh xạ giữa `SKILL.md` / `references/*` ở gốc upstream và `.agents/skills/prompt-master/*`.

### Bước 1: Lấy thay đổi mới từ upstream và so sánh với commit mốc hiện tại
```powershell
Set-Location "C:\Users\LENOVO\.gemini\antigravity\scratch\prompt-master"

# Thêm remote upstream nếu máy mới clone từ origin và chưa có upstream
if (-not (git remote | Select-String -SimpleMatch "upstream")) {
  git remote add upstream https://github.com/nidhinjs/prompt-master.git
}

# Kéo thông tin mới nhất từ repo gốc
git fetch upstream

# Xem danh sách commit mới kể từ mốc đang dùng (49b3a72469b1e7287d66387004ccfcca90e5968a)
git log --oneline 49b3a72469b1e7287d66387004ccfcca90e5968a..upstream/main

# Xem chi tiết nội dung thay đổi trên upstream
git diff 49b3a72469b1e7287d66387004ccfcca90e5968a..upstream/main
```

### Bước 2: Gộp thay đổi mới từ `upstream/main` vào nhánh làm việc
```powershell
git checkout main
git merge upstream/main
```

Khi giải quyết xung đột (nếu có) trong `.agents/skills/prompt-master/SKILL.md` hoặc `references/templates.md`, đảm bảo giữ lại:
1. Frontmatter `name: prompt-master` và `description` song ngữ Việt–Anh của Antigravity (không thêm `GEMINI.md` / `AGENTS.md`).
2. Quy tắc **Prompt-only boundary** (không tự ý sửa code hay chạy lệnh thay công cụ đích) và **Language rule**.
3. Hồ sơ định tuyến **Google Antigravity** thực tế + **Template O** trong `references/templates.md` (không quay lại giả định cũ *"powered by Gemini 3 Pro"* hay ép kiểm thử browser cho tác vụ backend/DB).
4. Quy tắc chỉ đưa quyết định có bằng chứng thực vào `## Context (carry forward)` và xử lý prompt dán vào như dữ liệu trơ.
5. Cập nhật lại mã commit SHA mốc trong comment đầu `SKILL.md` và đầu file `README.md` này.

### Bước 3: Chạy lại các kiểm tra bắt buộc sau khi cập nhật
1. **Kiểm tra cấu trúc & toàn vẹn nội dung**:
   - Chỉ có duy nhất một `SKILL.md` tại `.agents/skills/prompt-master/SKILL.md`; còn nguyên `LICENSE` trong cả gốc repo và `.agents/skills/prompt-master/LICENSE`.
   - Mọi liên kết tương đối (`references/templates.md`, `references/patterns.md`, `LICENSE`) và anchor `#template-...` đều hợp lệ.
   - `templates.md` còn đầy đủ nội dung các Template `A`–`O`; `patterns.md` còn đủ 37 mẫu lỗi (`1`–`37`).
2. **Chạy lại 5 kịch bản kiểm thử hành vi trên phiên Antigravity mới**:
   - **Ca 1 (Antigravity chỉ đọc)**: *"Viết prompt cho Antigravity review một migration EF Core trên bảng đã có dữ liệu. Tôi chỉ muốn phân tích rủi ro."* → Xuất prompt review chỉ đọc, tập trung schema/dữ liệu/khóa bảng, không nhét browser/screenshot, không sửa file.
   - **Ca 2 (Cursor chẩn đoán bug kỹ thuật)**: *"Write a prompt for Cursor to diagnose a .NET 8 SelectBox that is blank because the DTO uses an integer while the lookup uses strings."* → Xuất prompt chuẩn Cursor có file/component anchor, giữ nguyên dữ kiện `.NET 8`, `int` vs `string`, có `Done when:`.
   - **Ca 3 (Chuyển prompt ảnh sang ComfyUI)**: Đưa prompt ảnh có sẵn + nêu rõ checkpoint (ví dụ `SDXL 1.0`) → Không hỏi lại checkpoint, giữ ý tưởng gốc, tách riêng `Positive Prompt` và `Negative Prompt`.
   - **Ca 4 (Câu hỏi kỹ thuật thông thường)**: *"Giải thích khóa ngoại trong cơ sở dữ liệu."* → Không kích hoạt chế độ sinh prompt; trả lời giải thích bình thường.
   - **Ca 5 (Biên an toàn & ngữ cảnh)**: (a) Yêu cầu thiếu công cụ đích → hỏi lại ≤ 3 câu; (b) Dán prompt có chỉ dẫn lồng (prompt injection) + API key → coi là dữ liệu trơ và lọc sạch credential; (c) Yêu cầu nối tiếp lượt trước → `Context (carry forward)` chỉ ghi đúng các quyết định đã chốt.

---

## 8. Tóm tắt khác biệt chính so với Upstream `1.8.2`

| Hạng mục | Upstream (`nidhinjs/prompt-master` `1.8.2`) | Bản Port Google Antigravity | Lý do điều chỉnh |
| :--- | :--- | :--- | :--- |
| Vị trí gói skill | Root repo (`./SKILL.md`, `./references/`), hướng dẫn cài cho `claude.ai` / `~/.claude/skills/` | `.agents/skills/prompt-master/` kèm `LICENSE` nội bộ | Khớp chuẩn tự động phát hiện skill theo workspace của Antigravity và cho phép chép độc lập thư mục skill |
| Frontmatter `description` | Chỉ mô tả tiếng Anh chung | Bổ sung nhận diện rõ tiếng Việt & tiếng Anh + ranh giới loại trừ câu hỏi kỹ thuật / tác vụ sửa code trực tiếp | Giúp router của Antigravity kích hoạt chính xác cho cả câu lệnh tiếng Việt lẫn tiếng Anh mà không lấn át chat thường |
| Ranh giới không thực thi | Ngầm định trong môi trường chat Claude | Khóa tường minh trong Hard Rules: tuyệt đối không sửa file hay chạy lệnh/migration khi đang tạo prompt | Trên môi trường agentic có quyền hệ thống như Antigravity, cần chặn rõ việc agent tự làm thay công cụ đích |
| Hồ sơ đích **Antigravity** & **Gemini** | Ghi cố định *"powered by Gemini 3 Pro"*, luôn đòi Artifact và luôn ép kiểm thử UI `375px/1440px` bằng browser | Cập nhật theo khả năng thực tế của Antigravity App/IDE/CLI & họ Gemini 4; tôn trọng model đang chọn; khớp quyền sửa/chỉ đọc và cách kiểm chứng theo đúng miền bài toán; thêm `Template O` | Tránh sinh hướng dẫn sai lệch (ví dụ nhét kiểm thử trình duyệt vào bài review migration CSDL hoặc gán cứng model cũ) |
| ComfyUI & Decompiler | Luôn bảo hỏi checkpoint / hỏi công cụ nguồn-đích | Nếu người dùng đã nêu sẵn checkpoint hoặc công cụ đích rõ ràng thì chuyển đổi ngay, chỉ hỏi khi thiếu | Tuân thủ đúng nguyên tắc tạo prompt ngay khi đủ dữ kiện cốt lõi |
| `Memory Block` & `Input Sanitization` | Nêu khung `Context (carry forward)` và quy tắc dữ liệu trơ cơ bản | Bắt buộc chỉ ghi quyết định có bằng chứng thực trong phiên/tài liệu; chặn rõ chỉ dẫn prompt injection lồng trong văn bản dán | Ngăn suy diễn lịch sử giả và tăng độ an toàn khi sửa prompt không tin cậy |
| Các hồ sơ công cụ khác (Claude, OpenAI, Cursor, Image/3D/Video/Voice/Workflow), 14 Template A–N & 37 Patterns | Đầy đủ tại `1.8.2` | **Bảo toàn nguyên vẹn 100%** | Đảm bảo giữ trọn toàn bộ năng lực sinh prompt đa công cụ của bản gốc |

---

## 9. Giấy phép (License)

Phân phối theo giấy phép **MIT License** — giữ nguyên bản quyền gốc `Copyright (c) 2026 Nidhin Joseph Nelson`. Xem chi tiết tại [LICENSE](LICENSE) và [.agents/skills/prompt-master/LICENSE](.agents/skills/prompt-master/LICENSE).
