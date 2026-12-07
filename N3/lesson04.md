AIDD · Session 01 · Lesson 04 · Bài đọc
Làm việc an toàn với agent
1. Agent làm hỏng, quay về bằng cách nào
Chị Linh cần đổi tên trường ngày hạn due thành dueDate. Nam giao việc cho agent trong ứng dụng Todo (JavaScript, Node) của nhóm. Agent đổi tên trong src/tasks.js, nhưng src/filters.js vẫn đọc t.due: npm test báo 4 test, 1 qua, 3 lỗi.

Nam muốn về đúng lúc 4/4 test qua. Bảo agent sửa ngược lại thì không gì bảo đảm nó trả về đúng từng dòng cũ.

Chị Linh
Đổi tên trường
ngày hạn
due thành dueDate
Nam giao việc,
agent sửa (minh họa)
src/tasks.js
{ id: 'T1', …,
dueDate: '2026-12-06', … }
đã đổi
src/filters.js
… !t.done && t.due < today
vẫn tên cũ
npm test · chạy thật
1 qua
3 lỗi · 4 test
Nam hỏi
Agent đã đổi
những gì?
Về đúng lúc 4/4
test qua bằng
cách nào?
Bảo agent sửa ngược lại
không bảo đảm đúng
từng dòng cũ
Cần một bản lưu nằm ngoài agent
Hình 1.1: Một file đã đổi, file kia vẫn tên cũ (agent là minh họa, test chạy thật).
Nam cần một bản lưu nằm ngoài agent. Đó là gì, và về lại bằng lệnh nào?

2. Điểm lưu, chế độ duyệt và quay lui
2.1. Commit trước khi giao việc
Commit là điểm lưu của git: ghi lại mọi file git đang theo dõi, đúng như lúc đó.

Trước khi giao việc

Sao chép
npm test
git add .
git commit -m "Thêm hàm đánh dấu việc đã xong (4/4 test)"
git status
Kết quả ghi lại: Node 22.17.0, npm 10.9.2, git 2.52.0, ngày 28/11/2026 (gộp dòng tổng kết test, bỏ 8 dòng create mode)

# tests 4 · # pass 4 · # fail 0
[main (root-commit) 3c0c1ed] Thêm hàm đánh dấu việc đã xong (4/4 test)
 8 files changed, 59 insertions(+)
On branch main
nothing to commit, working tree clean
Test qua rồi mới commit: một commit ứng với một trạng thái chạy được, kèm câu mô tả rõ.
3c0c1ed: mã commit; từ đây git biết agent đổi file nào, dòng nào.
working tree clean: không còn thay đổi chưa lưu. Chỉ giao việc khi git status sạch.
trước đó
3c0c1ed
điểm lưu · 4/4 test
chưa commit · của agent
src/tasks.js: due thành dueDate
1/4 test qua
git status --short · git diff --stat
đọc phần khác giữa ô đỏ và commit
git restore .
1 commit = 1 trạng thái
chạy được
Hình 2.1: Commit 3c0c1ed là điểm lưu; thay đổi của agent nằm sau nó.
2.2. Chế độ duyệt: mỗi chế độ bỏ bớt câu hỏi nào
Chế độ duyệt (permission mode) quy định agent phải hỏi các bạn trước việc gì (Claude Code, đối chiếu tài liệu ngày 28/11/2026):

Chế độ	Sửa file trong dự án	Chạy lệnh
Hỏi trước (Manual)	Hỏi	Hỏi
Tự nhận sửa file (acceptEdits)	Tự làm	Tự chạy mkdir, touch, rm, rmdir, mv, cp, sed; lệnh khác hỏi
auto	Tự làm	Bộ phân loại (classifier), một model khác, chặn lệnh nó cho là rủi ro
Bấm Shift+Tab để chuyển chế độ. Từ bản 2.1.283, công cụ mở sẵn ở auto.
Càng ít câu hỏi càng nhanh, nhưng càng ít lần được đọc trước. Mới bắt đầu: hỏi trước; nới ra khi đã có commit và test.
2.3. Quay lui bằng git
Khi agent làm hỏng: xem trạng thái, xem diff, rồi khôi phục.

Xem agent đã đổi gì

Sao chép
git status --short
git diff --stat
Kết quả ghi lại (cùng máy, cùng ngày)

 M src/tasks.js
 src/tasks.js | 6 +++---
 1 file changed, 3 insertions(+), 3 deletions(-)
git diff · ba dòng agent đổi trong src/tasks.js

Sao chép
-  { id: 'T1', title: 'Gửi báo cáo tuần', due: '2026-12-06', done: false },
-  { id: 'T2', title: 'Họp nhóm', due: '2026-12-07', done: false },
-  { id: 'T3', title: 'Duyệt giao diện', due: '2026-12-06', done: true },
+  { id: 'T1', title: 'Gửi báo cáo tuần', dueDate: '2026-12-06', done: false },
+  { id: 'T2', title: 'Họp nhóm', dueDate: '2026-12-07', done: false },
+  { id: 'T3', title: 'Duyệt giao diện', dueDate: '2026-12-06', done: true },
Khôi phục rồi kiểm lại

Sao chép
git restore .
npm test
git status --short
Kết quả ghi lại: git restore và git status --short không in gì

# tests 4 · # pass 4 · # fail 0
M: file git đang theo dõi, đã khác commit.
git restore .: đưa mọi file đang theo dõi trong thư mục hiện tại (dấu chấm) về commit; thay đổi chưa commit bị bỏ hẳn.
/rewind (hoặc Esc hai lần) là lệnh quay lại của công cụ: khôi phục sửa đổi agent làm bằng công cụ sửa file, không theo dõi file chỉ bị lệnh shell đổi. Tài liệu khuyên dùng git cho lịch sử lâu dài.
Lớp 1 · trước khi giao
Commit
npm test 4/4 rồi commit
git status: sạch
có điểm lưu để quay về
Lớp 2 · trong lúc làm
Chế độ duyệt
đọc trước khi agent
sửa file, chạy lệnh
mới bắt đầu: Manual
ít lỗi lọt qua
Lớp 3 · khi đã hỏng
Quay lui bằng git
xem trạng thái, xem diff
git restore .
về lại 4/4 test
Giới hạn: git chỉ cứu được file git theo dõi
Hình 2.2: Ba lớp an toàn và giới hạn của git.
2.4. Mô phỏng: quay lui trong bốn tình huống
Chọn tình huống, bấm Tiếp theo; mỗi bước là một lệnh đã chạy thật.

Tình huống

Thư mục sạch, agent làm hỏng

Tự động chạy

Lùi lại

Tiếp theo

Thử lại
Tốc độ

Vừa
Sẵn sàng
Các bước (bước đang xét được tô đỏ)

Nam git add . && git commit -m "Thêm hàm đánh dấu việc đã xong (4/4 test)"
Agent Sửa src/tasks.js: due thành dueDate
Nam git status --short
Nam git diff --stat
Nam git restore .
Nam git status --short
Kết quả lệnh ở bước này

Trạng thái thật sau bước này

Commit mới nhất	(chưa có commit)
Dòng của Nam trong src/app.js	Không có
Trường ngày hạn trong src/tasks.js	due
data/tasks.json	Không dùng ở tình huống này
npm test	4/4 test qua
Kết quả ghi lại từ lần chạy thật: Node 22.17.0, git 2.52.0, ngày 28/11/2026, trên bản sao repo mẫu. Bước của agent là minh họa, thay bằng đúng thay đổi đó.

Thư mục sạch, agent làm hỏng. Nam đã viết xong hàm đánh dấu việc đã xong, chưa commit. Thư mục chưa có commit nào. Bấm Tiếp theo.
3. Áp dụng vào việc đổi tên trường ngày hạn
Mỗi ví dụ áp dụng một ý của mục 2.

Bấm vào từng ví dụ để xem chi tiết và chạy mã.


Ví dụ 1
Kiểm trước khi giao việc
Áp dụng mục 2.1: ba điều phải thấy trước khi giao.
Xem ví dụ

Ví dụ 2
Chọn chế độ cho ba việc
Áp dụng mục 2.2: chọn chế độ duyệt cho ba việc của Nam.
Xem ví dụ

Ví dụ 3
Làm lại việc đổi tên từ commit sạch
Áp dụng mục 2.3: đọc trạng thái, diff, test để quyết định giữ hay bỏ.
Xem ví dụ
4. Lỗi thường gặp và bảng quyết định
4.1. Giao việc khi phần của mình chưa commit
Tình huống. Nam thêm một dòng vào src/app.js, chưa commit, rồi giao việc đổi tên. Agent lại làm hỏng src/tasks.js.

Cách sai cần tránh
// src/app.js: dòng Nam vừa thêm, chưa commit
console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
Chạy thử từ commit ac5ae1d:

Bước	Việc	Kết quả	Dòng của Nam
1	Agent sửa src/tasks.js	1/4 test qua	Có
2	git status --short	M src/app.js, M src/tasks.js	Có
3	git restore .	4/4 test qua	Mất
Vì sao. Git chỉ biết file nào khác commit, không biết ai sửa; lệnh khôi phục đưa mọi file về commit (mục 2.3).

Cách sửa. Commit phần của mình trước khi giao việc.

Commit dòng của Nam trước

Sao chép
git add src/app.js
git commit -m "In thời điểm cập nhật"
Kết quả ghi lại

[main 18bdc52] In thời điểm cập nhật
 1 file changed, 1 insertion(+)
Lần sau, git status --short chỉ còn M src/tasks.js; khôi phục xong, dòng của Nam còn, 4/4 test.

4.2. Để agent tự xóa dữ liệu git không theo dõi
Tình huống. data/tasks.json là danh sách việc thật; .gitignore (danh sách bỏ qua của git) có dòng data/. Nam bật chế độ tự nhận sửa file, agent dọn dự án và xóa file.

Cách sai cần tránh
# Chế độ tự nhận sửa file: chạy luôn, không hỏi (minh họa)
rm data/tasks.json
Chạy thử từ commit 18bdc52:

Bước	Lệnh	Kết quả	File dữ liệu
1	git check-ignore -v data/tasks.json	.gitignore:1:data/	Có
2	git status --short	Không in gì	Có
3	rm data/tasks.json	Không hỏi	Mất
4	git restore .	Không in gì	Mất
Vì sao. File chưa từng nằm trong commit nào, git không có gì để khôi phục (mục 2.1). /rewind cũng không theo dõi file bị lệnh shell xóa.

Cách sửa. Gần dữ liệu thật thì giữ chế độ hỏi trước, đọc kỹ mọi lệnh rm. git status --short --ignored in !! data/: thư mục nằm ngoài mọi commit, cần bản sao lưu riêng.

4.3. Bảng quyết định
Tình huống	Làm gì
Chưa có commit hoặc test	Hỏi trước
Commit sạch, có test	Có thể tự nhận sửa file, đọc diff ở cuối
Dữ liệu thật, cấu hình, ngoài git	Hỏi trước, đọc kỹ lệnh xóa
Chế độ nào thì kết quả cuối vẫn do các bạn duyệt và chịu trách nhiệm.

5. Tự kiểm tra
Học cùng AI

Câu lệnh mẫu: "Cho mình ba tình huống agent làm hỏng dự án để mình tự chọn lệnh git quay lui; không đưa đáp án trước khi mình trả lời."
Kiểm chứng: AI nói git restore . cứu được file trong thư mục bị .gitignore bỏ qua? Đối chiếu mục 4.2: file vẫn mất.