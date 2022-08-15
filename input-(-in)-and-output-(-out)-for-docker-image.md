# input (/in)
```
/in
├── annotations  # annotation files folder
├── assets  # image files folder
├── config.yaml  # hyper-parameter config file
├── env.yaml  # ymir config file
├── candidate-index.tsv # training index file
├── train-index.tsv # training index file
└── val-index.tsv # validation index file
```

## /in/config.yaml training task example
```
backbone_name: swin_nano
batch_size: 2
class_names:
- dog
epochs: 5
eval_size: 640
gpu_count: 1
gpu_id: '0'
learning_rate: 0.0001
num_workers: 2
task_id: t000000100000166d7761660213748
weight_save_interval: 100
```

## /in/env.yaml training task example
```
input:                                                                                                      
  annotations_dir: /in/annotations                                                                        
  assets_dir: /in/assets                                                                                  
  candidate_index_file: /in/candidate-index.tsv                                                                 
  config_file: /in/config.yaml                                                                            
  models_dir: /in/models                                                                                  
  root_dir: /in
  training_index_file: /in/train-index.tsv
  val_index_file: /in/val-index.tsv
output:
  infer_result_file: /out/infer-result.json
  mining_result_file: /out/result.tsv
  models_dir: /out/models
  monitor_file: /out/monitor.txt
  root_dir: /out
  tensorboard_dir: /out/tensorboard
  training_result_file: /out/models/result.yaml
run_infer: false
run_mining: false
run_training: train
task_id: t000000100000166d7761660213748
```

## /in/train-index.tsv training task example
```
/in/assets/./30/a4d09c8c143d7638684a865389dfc21229cf1d30.jpeg   /in/annotations/./30/a4d09c8c143d7638684a865389dfc21229cf1d30.txt
/in/assets/./06/c8842f4316cfb6ab7fc7d3319bbf54f2361d5806.jpeg   /in/annotations/./06/c8842f4316cfb6ab7fc7d3319bbf54f2361d5806.txt
/in/assets/./c5/cc5b0b4ae72c9ac9c503e0429e943c1d441699c5.jpeg   /in/annotations/./c5/cc5b0b4ae72c9ac9c503e0429e943c1d441699c5.txt
...
```

## /in/val-index.tsv training task example
```
/in/assets/./76/447209480f478da85f51b2eba236b7c78942f576.jpeg   /in/annotations/./76/447209480f478da85f51b2eba236b7c78942f576.txt
/in/assets/./b0/74ec6d6edc1d3222eb067fcfb5f698afa4c1a0b0.jpeg   /in/annotations/./b0/74ec6d6edc1d3222eb067fcfb5f698afa4c1a0b0.txt
/in/assets/./17/da72f037bc56b1c21a076c1c0aef1157f3f19417.jpeg   /in/annotations/./17/da72f037bc56b1c21a076c1c0aef1157f3f19417.txt
...
```

## /in/candidate-index.tsv mining/infer task example
```
/in/assets/./76/447209480f478da85f51b2eba236b7c78942f576.jpeg
/in/assets/./b0/74ec6d6edc1d3222eb067fcfb5f698afa4c1a0b0.jpeg
/in/assets/./17/da72f037bc56b1c21a076c1c0aef1157f3f19417.jpeg
...
```

# output (/out) training task example
```
/out
├── models
│   ├── checkpoint.pth
│   ├── result.yaml
│   └── ymir-info.yaml
├── monitor.txt
├── tensorboard
└── ymir-executor-out.log
```