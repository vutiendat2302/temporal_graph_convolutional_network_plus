# T-GCN-PyTorch (Phiên bản Cải tiến - Nhóm 15)

Đây là mã nguồn thực hiện đề tài **"Khảo sát và Cải tiến Mạng Nơ-ron Đồ thị cho Dự báo Giao thông tại Hà Nội"**.

Dự án này được phát triển dựa trên kiến trúc T-GCN gốc (PyTorch implementation) từ bài báo: [T-GCN: A Temporal Graph Convolutional Network for Traffic Prediction](https://arxiv.org/abs/1811.05320).

**Điểm mới trong phiên bản của Nhóm 15:**
* **Dữ liệu:** Sử dụng bộ dữ liệu giao thông thực tế khu vực Thanh Xuân Trung, Hà Nội (thu thập qua Google Maps API).
* [cite_start]**Mô hình:** Tích hợp cơ chế **Attention Không gian - Thời gian (Spatial-Temporal Attention)** và các yếu tố ngoại cảnh (Thời tiết, Tai nạn) để nâng cao độ chính xác dự báo [cite: 494-506].

## Yêu cầu cài đặt (Requirements)

Đảm bảo môi trường của bạn đã cài đặt các thư viện sau:

* numpy
* matplotlib
* pandas
* torch
* pytorch-lightning>=1.3.0
* torchmetrics>=0.3.0
* python-dotenv

## Huấn luyện Mô hình (Model Training)

Dưới đây là các lệnh mẫu để huấn luyện các biến thể mô hình khác nhau:

```bash
# Huấn luyện mô hình GCN (Chỉ không gian)
python main.py --model_name GCN --max_epochs 3000 --learning_rate 0.001 --weight_decay 0 --batch_size 64 --hidden_dim 100 --settings supervised --gpus 1

# Huấn luyện mô hình GRU (Chỉ thời gian)
python main.py --model_name GRU --max_epochs 3000 --learning_rate 0.001 --weight_decay 1.5e-3 --batch_size 64 --hidden_dim 100 --settings supervised --gpus 1

# Huấn luyện mô hình T-GCN (Kết hợp Không gian - Thời gian)
python main.py --model_name TGCN --max_epochs 3000 --learning_rate 0.001 --weight_decay 0 --batch_size 32 --hidden_dim 64 --loss mse_with_regularizer --settings supervised --gpus 1