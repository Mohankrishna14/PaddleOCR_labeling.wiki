First

```
pip install paddlepaddle
pip install paddleOCR
pip install paddleX

```

Step:-1

```
nano ~/PaddleOCR_labeling/run_ppocrlabel.sh
```

Add this 

```

#!/bin/bash
# --- PPOCRLabel Launcher ---

cd ~/PaddleOCR_labeling

# 1. Activate venv
source venv/bin/activate

# 2. Disable OpenCV Qt conflicts
mv venv/lib/python3.12/site-packages/cv2/qt \
   venv/lib/python3.12/site-packages/cv2/qt_disabled 2>/dev/null

# 3. Qt environment setup
export VENV="$PWD/venv"
export QT_QPA_PLATFORM=xcb
export QT_PLUGIN_PATH="$VENV/lib/python3.12/site-packages/PyQt5/Qt5/plugins"
export QT_QPA_PLATFORM_PLUGIN_PATH="$VENV/lib/python3.12/site-packages/PyQt5/Qt5/plugins/platforms"
export LD_LIBRARY_PATH="$VENV/lib/python3.12/site-packages/PyQt5/Qt5/lib:$LD_LIBRARY_PATH"

# 4. Launch PPOCRLabel
python3 PPOCRLabel.py
```

Step:-2

```
chmod +x ~/PaddleOCR_labeling/run_ppocrlabel.sh
```

```
./run_ppocrlabel.sh
```