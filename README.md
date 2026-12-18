# BMC_STT_deps

Mã nguồn các thư viện native mà BMC_STT build ra: sherpa-onnx, ONNX Runtime và
những thư viện chúng dùng. Mỗi thư mục là nguyên vẹn mã nguồn của một phiên
bản gốc (cùng mã băm cây git với commit gốc); danh sách, nguồn và commit gốc ở
DEPS.lock. Mỗi thư viện cũng có nhánh riêng cùng tên.

Giấy phép: mỗi thư mục giữ giấy phép của dự án gốc.

Cập nhật: sửa native/deps.tsv trong BMC_STT rồi chạy
native/tools/mirror_deps.sh và native/tools/assemble_src.sh.
