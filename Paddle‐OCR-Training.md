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

Det Training Command

```
 python main.py -c paddlex/configs/modules/text_detection/PP-OCRv4_mobile_det.yaml  -o Global.mode=train  -o Global.dataset_dir=processed_det_dataset/
```


Step 4:- 

```
import os
import shutil

# === CONFIGURATION ===
dataset_root = 'krishna'  # Root directory containing original txt files and images
train_label_file = os.path.join(dataset_root, 'train_data/det/train.txt')
val_label_file = os.path.join(dataset_root, 'train_data/det/val.txt')

output_dataset_dir = 'processed_det_dataset'     # New dataset folder
images_folder_name = 'images'                             # Folder name to store images in new dataset
images_output_dir = os.path.join(output_dataset_dir, images_folder_name)

# Create necessary directories
os.makedirs(images_output_dir, exist_ok=True)

def process_label_file(label_file_path, output_txt_name):
    new_lines = []
    with open(label_file_path, 'r') as f:
        lines = f.readlines()
    
    for line in lines:
        line = line.strip()
        if not line:
            continue
        image_path, label = line.split('\t', 1)
        abs_image_path = os.path.join(dataset_root, image_path)
        filename = os.path.basename(image_path)
        new_image_path = os.path.join(images_folder_name, filename)

        # Copy image to output images directory
        shutil.copy(abs_image_path, os.path.join(images_output_dir, filename))

        # Write new line with updated path
        new_lines.append(f'{new_image_path}\t{label}')
    
    # Save updated label file
    with open(os.path.join(output_dataset_dir, output_txt_name), 'w') as f:
        f.write('\n'.join(new_lines))
    
    print(f" ^|^e Processed {len(new_lines)} entries in {output_txt_name}")
    return new_lines

# === Process train and val files ===
process_label_file(train_label_file, 'train.txt')
process_label_file(val_label_file, 'val.txt')

print(f"\n ^|^e All data saved in: {output_dataset_dir}")

```

Rec Model Conversion

```
 mo --input_model mohan/paddle_ocr_onnx/inference.onnx --output_dir mohan/openvino_model --input_shape "[-1,3,48,-1]"
```

ONNX Model conversion
```
 paddlex --paddle2onnx --paddle_model_dir output/best_accuracy/inference/ --onnx_model_dir det_paddle_ocr_onnx --opset_version 11
```
