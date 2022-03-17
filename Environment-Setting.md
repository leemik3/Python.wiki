# Environment Setting (개발 환경 설정)

## GPU setting
ME : D:\install\tensorflowGPU관련 - 차례대로 install

[tensorflow 공식 documentation](https://www.tensorflow.org/install/gpu?hl=ko)
1. **NVIDIA® GPU 드라이버** - CUDA® 11.2에는 450.80.02 이상이 필요합니다.
- ME : NVIIDA GeForce GTX 965M
2. **CUDA® Toolkit** - TensorFlow는 CUDA® 11.2(TensorFlow 2.5.0 이상)를 지원합니다.
![image](https://user-images.githubusercontent.com/57309696/158792660-57622fb2-dbe6-4444-9a44-c4ce9a6102cf.png)

3. CUPTI는 CUDA® Toolkit과 함께 제공됩니다.
4. **cuDNN SDK 8.1.0(cuDNN 버전)**
- ME : D:\install\tensorflowGPU관련\cudnn-11.2-windows-x64-v8.1.0.77\cuda 의 lib, include 폴더를 C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.2 의 lib, include 폴더에 복사

[GPU 사용 여부 확인]
```
from tensorflow.python.client import device_lib
print(device_lib.list_local_devices())
```