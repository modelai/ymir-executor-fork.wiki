# import extra model

## import extra model for yolov5
- create a tar file with weight file `best.pt` and config file `ymir-info.yaml`
```
$ tar -cf yolov5_best.tar best.pt ymir-info.yaml
$ cat ymir-info.yaml
class_names:
- dog
executor_config:
  class_names:
  - dog
models:
- best.pt
task_context:
  executor: youdaoyzbx/ymir-executor:ymir1.1.0-yolov5-cu102-tmi
  mAP: 0.7413740744410195
  producer: ymir  # producer must be ymir!!!
  task_parameters: '{"keywords": ["dog"]}'
```

![图片](https://user-images.githubusercontent.com/5005182/184783723-1ce48603-1254-4ed9-90ba-c1dd8510dc79.png)

## import extra model for mmdetection yolox
- download model weight from [mmdetection-yolox](https://github.com/open-mmlab/mmdetection/tree/master/configs/yolox)
- create or download [ymir-info.yaml](https://github.com/yzbx/ymir-executor-fork/releases/download/dataset/ymir-info.yaml)
- create tar file
```
tar -cf ymir1.1.0-mmdet-yolox-coco-weight.tar ymir-info.yaml yolox_*_8x8_300e_coco_*.pth
```

# 1. training a model

![图片](https://user-images.githubusercontent.com/5005182/183560521-30f99e0b-5ffc-4375-9373-531ecb72f655.png)

# 2. training another model with pretrained model (use yolov5 docker image for example)

![图片](https://user-images.githubusercontent.com/5005182/183560932-a4c9d4e0-e5ae-41a0-ab80-8d0b5659032b.png)

# 3. download and view your ymir model

![图片](https://user-images.githubusercontent.com/5005182/184782833-a2324a7f-ea5e-4076-9bea-553d26351d0a.png)

```
$ tar -xf 93c88c3c1ddd9b9ae977de7d7aead05821b072d2
$ ls
93c88c3c1ddd9b9ae977de7d7aead05821b072d2  F1_curve.png  R_curve.png            val_batch2_labels.jpg
best.onnx                                 hyp.yaml      result.yaml            val_batch2_pred.jpg
best.pt                                   last.pt       val_batch0_labels.jpg  ymir-info.yaml
confusion_matrix.png                      opt.yaml      val_batch0_pred.jpg
epoch8.pt                                 P_curve.png   val_batch1_labels.jpg
epoch9.pt                                 PR_curve.png  val_batch1_pred.jpg
```