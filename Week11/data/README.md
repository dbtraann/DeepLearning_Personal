# Dữ liệu BTL03

Dữ liệu của bài nặng khoảng 300 MB nên không đưa lên GitHub, toàn bộ để trên Google Drive:
https://drive.google.com/drive/folders/1TdOWUm0-7Fj0rm8VXhpHIKj81pqh7-dY?usp=sharing

Thư mục data trên Drive gồm:
* car_detection.zip: ảnh xe và không phải xe, dùng cho ObjDetection_pytorch
* fer2013.tar.gz: dữ liệu cảm xúc khuôn mặt FER2013, dùng cho Emotion_CNN_pytorch và Emotion_CNN_augment_pytorch
* gender_64x64_npy.zip: ảnh khuôn mặt 64 x 64 dạng npy, dùng cho Gender_CNN_pytorch và Gender_CNN_callbacks_pytorch
* hand_segmentation_depth.zip: ảnh độ sâu bàn tay, dùng cho SegNet_pytorch

MNIST được tải trực tiếp bằng torchvision trong notebook nên không có trong thư mục này.
