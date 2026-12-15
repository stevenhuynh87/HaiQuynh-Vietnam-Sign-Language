# Vietnamese Sign Language Recognition and Speech Synthesis Using Computer Vision

## Mục tiêu đề tài
Xây dựng hệ thống nhận diện ngôn ngữ ký hiệu tiếng Việt từ video (100 lớp, đánh giá bằng Macro-F1)
và chuyển kết quả nhận diện thành giọng nói.

## Cấu trúc repo
    notebooks/        notebook baseline và thí nghiệm
    src/              mã nguồn: dataset, model, train, evaluate
    configs/          cấu hình thí nghiệm
    results/          kết quả, biểu đồ (không commit checkpoint)
    docs/literature/  ghi chú các bài đọc

## Cài đặt
    python -m venv .venv
    source .venv/Scripts/activate
    pip install -r requirements.txt

Cần cài PyTorch bản có CUDA theo hướng dẫn tại pytorch.org.

## Dữ liệu
Dataset không được đưa lên repo. Đặt dữ liệu vào thư mục `dataset/` gồm: `train/`, `public_test/`,
`private_test/`, `label_mapping.pkl`.

## Phần cứng
- GPU: NVIDIA RTX A1000 (TODO: ghi VRAM từ `nvidia-smi`)
- Hạn nộp luận văn: TODO
