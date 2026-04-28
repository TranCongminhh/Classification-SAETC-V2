
    HƯỚNG DẪN CÀI ĐẶT VÀ SỬ DỤNG CHƯƠNG TRÌNH
    ĐỒ ÁN HỌC MÁY - PHÂN LOẠI U NÃO TỪ ẢNH MRI VỚI MÔ HÌNH SAETCN V2

    THÔNG TIN NHÓM THỰC HIỆN

    Lớp Học Phần: Học máy (2)

    GVHD: Th.S Nguyễn Đỗ Công Pháp

    Thành viên:

    Trần Công Minh - 23IT167

    Nguyễn Khánh Nguyên - 23IT184

    Nguyễn Văn Cương - 23IT034

    Lê Duy Đạt - 23IT048

    Trần Thị Thu Trang - 23IT282

    MÔ TẢ NGẮN GỌN
    Chương trình sử dụng kiến trúc học sâu SAETCN V2 (có tích hợp cơ chế SE Block Attention và Depthwise Convolution) để phân loại 4 lớp ảnh MRI não:

    Glioma (U thần kinh đệm)

    Meningioma (U màng não)

    Pituitary (U tuyến yên)

    No Tumor (Não khỏe mạnh)

    Độ chính xác đạt được: 98.06%

    ====================================================================
    CÁCH 1: XEM VÀ CHẠY TRÊN KAGGLE (KHUYẾN NGHỊ)

    Do mô hình cần tài nguyên GPU mạnh để huấn luyện và dự đoán, nhóm khuyến nghị thầy/cô xem và chạy trực tiếp trên môi trường Kaggle đã được thiết lập sẵn.

    Bước 1: Truy cập vào đường dẫn Notebook Kaggle của nhóm:
    https://www.kaggle.com/code/minhtrncng123/notebook0e21636c87

    Bước 2: Xem kết quả có sẵn (Không cần chạy code):

    Cuộn trang từ trên xuống dưới để xem toàn bộ quá trình tiền xử lý, huấn luyện và đánh giá.

    Ở cuối Notebook có các biểu đồ Ma trận nhầm lẫn (Confusion Matrix) và trực quan hóa bản đồ nhiệt Grad-CAM.

    Bước 3: Chạy lại mô hình (Nếu cần):

    Nhấn vào nút "Copy & Edit" (hoặc "Edit") ở góc trên bên phải.

    Ở cột bên phải (Settings), bật "Accelerator" lên "GPU T4 x2".

    Nhấn "Run All" để chạy lại toàn bộ quy trình.

    ====================================================================
    CÁCH 2: CHẠY TRÊN MÁY TÍNH CÁ NHÂN (LOCAL)

    Nếu thầy/cô muốn chạy file mã nguồn (.ipynb hoặc .py) trực tiếp trên máy tính cá nhân, vui lòng thực hiện các bước sau:

    Bước 1: Yêu cầu hệ thống:

    Python 3.8 trở lên.

    Khuyến nghị có GPU hỗ trợ CUDA (NVIDIA).

    Bước 2: Cài đặt thư viện:
    Mở Terminal / Command Prompt và chạy lệnh sau để cài đặt các thư viện cần thiết:

    pip install torch torchvision numpy pandas matplotlib seaborn opencv-python pillow scikit-learn

    Bước 3: Chuẩn bị dữ liệu và Model:

    Giải nén bộ dữ liệu "Brain Tumor MRI Dataset v2" vào cùng thư mục chứa code.

    Đảm bảo file trọng số tốt nhất "model_Best.pth" nằm trong cùng thư mục (hoặc cập nhật lại đường dẫn trong file code).

    Bước 4: Chạy chương trình:

    Mở file Notebook (file .ipynb) bằng Jupyter Notebook hoặc Visual Studio Code.

    Chạy lần lượt các Cell để xem kết quả.

    Lưu ý: Bỏ qua (comment) đoạn code huấn luyện (training loop) và chỉ chạy đoạn code "load_state_dict" để load file "model_Best.pth" nhằm kiểm tra kết quả ngay lập tức mà không phải train lại.

    ====================================================================
    3. link dataset: https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset

    link model https://www.kaggle.com/datasets/minhtrncng123/model4