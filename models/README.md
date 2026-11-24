# Pre-trained machine learning models, labels and anchors

## Licensing of models

All `*_neutron_95.tflite`, `*_neutron_952.tflite` and `*_neutron_937.tflite` models are compiled
from the corresponding original models below using eIQ Neutron SDK 3.3.0
`neutron-compiler --target <imx95|imx952|imx937>`. The i.MX 937 set covers the four DMS models
(face detection, face landmark, iris landmark and YOLOv4-tiny smoking/calling).
They retain the original models' licenses. Use each one only with a compatible Neutron runtime for its
target (for example, the i.MX 937 models are not substitutes for the i.MX 95 or i.MX 952 variants).
Update GoPoint's download-manifest SHA-1 checksums when regenerating these files.

Model  | File    | License | Origin
---    | ---     | ---     | --- 
MediaPipe BlazePalm Detector | palm_detection_full_quant.tflite | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [MediaPipe](https://github.com/google/mediapipe/blob/master/docs/solutions/models.md). Authors: Fan Zhang, Google; Valentin Bazarevsky, Google; Andrey Vakunov, Google; Andrei Tkachenka, Google; George Sung, Google; Chuo-Ling Chang, Google; Matthias Grundmann, Google
MediaPipe Hand Landmark | hand_landmark_full_quant.tflite | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [MediaPipe](https://github.com/google/mediapipe/blob/master/docs/solutions/models.md). Authors: Fan Zhang, Google; Valentin Bazarevsky, Google; Andrey Vakunov, Google; Andrei Tkachenka, Google; George Sung, Google; Chuo-Ling Chang, Google; Matthias Grundmann, Google
MediaPipe BlazeFace Short Range | face_detection_ptq.tflite | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [MediaPipe](https://github.com/google/mediapipe/blob/master/docs/solutions/models.md). Author: Valentin Bazarevsky, Google
MediaPipe Face Mesh | face_landmark_ptq.tflite | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [MediaPipe](https://github.com/google/mediapipe/blob/master/docs/solutions/models.md). Authors: Ivan Grishchenko, Google; Artsiom Ablavatski, Google; Yury Kartynnik, Google
MediaPipe Iris | iris_landmark_ptq.tflite | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [MediaPipe](https://github.com/google/mediapipe/blob/master/docs/solutions/models.md). Authors: Andrey Vakunov, Google; Ivan Grishchenko, Google; Artsiom Ablavatski, Google; Dmitry Lagun, Google
FaceNet | facenet_int_quantized.tflite | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [Face Recognition with FaceNet Android](https://github.com/shubham0204/FaceRecognition_With_FaceNet_Android/)
MobileNetV1 | mobilenet_v1_1.0_224.tflite<br>mobilenet_v1_1.0_224_quant_uint8_float32.tflite | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [TensorFlow-Slim image classification model library](https://github.com/tensorflow/models/tree/master/research/slim)
MobileNetV1 | mobilenet_v1_1.0_224_quant.tflite | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [Google Coral](https://github.com/google-coral/test_data)
MoveNet     | movenet_quant.tflite<br>movenet_single_pose_lightning.tflite | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [google/movenet](https://www.kaggle.com/models/google/movenet/frameworks/tensorFlow2/variations/singlepose-lightning)
MediaPipe BlazePose Detector | pose_detection_quant.tflite | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [MediaPipe](https://github.com/google/mediapipe/blob/master/docs/solutions/models.md). Author: Valentin Bazarevsky, Google
MediaPipe BlazePose GHUM 3D | pose_landmark_lite_quant.tflite | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [MediaPipe](https://github.com/google/mediapipe/blob/master/docs/solutions/models.md). Authors: Valentin Bazarevsky, Google; Ivan Grishchenko, Google; Eduard Gabriel Bazavan, Google
MediaPipe Selfie Segmentation | selfie_segmenter_int8.tflite<br>selfie_segmenter_landscape_int8.tflite | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [MediaPipe](https://github.com/google/mediapipe/blob/master/docs/solutions/models.md). Authors: Tingbo Hou, Google; Siargey Pisarchyk, Google; Karthik Raveendran, Google.
SSD-Lite MobileNetV2 | ssdlite_mobilenet_v2_coco_no_postprocess.tflite<br>ssdlite_mobilenet_v2_coco_quant_uint8_float32_no_postprocess.tflite | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [TensorFlow 1 Detection Model Zoo](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tf1_detection_zoo.md#mobile-models)
SSD MobileNetV2 COCO | ssd_mobilenet_v2_coco_quant_postprocess.tflite | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [Google Coral](https://github.com/google-coral/test_data)
SSD MobileNetV2 COCO Labels | coco_labels_list.txt | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [Google Coral](https://github.com/google-coral/test_data)
YOLOv4-tiny | yolov4_tiny_smk_call.tflite | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [darknet](https://github.com/AlexeyAB/darknet/)
Keypoint classifier | keypoint_classifier.tflite | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [Kazuhito00](https://github.com/Kazuhito00/hand-gesture-recognition-using-mediapipe)