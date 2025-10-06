step 1:-

```
python3 PPOCRLabel.py 
```

step 2:- 

```
python3 gen_ocr_train_val_test.py --trainValTestRatio 8:2  --datasetRootPath images_pt/
```

Step 3:-

```
python3 create_data.py --parent_folder ./train_data_main/ --dataset_name  mydataset --train_ratio 0.9
```