This guide explains how you can convert PyTorch models to NCNN models for Upscayl. Only

## Prerequisites
- [chaiNNer](https://github.com/chaiNNer-org/chaiNNer)
  - [https://gist.github.com/aaronliu0130/38b996f360dfee86d71130f129920f3a/raw/f06e711e03a4a239e6dc041fadf890a26fdd979a/pth2bin.chn
  - If you will force chaiNNer to use system Python, you have to use Python 3.9 due to packages not supporting later versions. Ignore this if you don't know what it means.
- A model in PyTorch (.pth) format. This guide is for converting PyTorch to NCNN (Upscayl's format) only.
- A Text Editor

## Steps

### Install chaiNNer and inside the dependency manager (the download button in the top right corner), install PyTorch, ONNX and NCNN.
### Set the correct GPU under the ONNX tab of the settings if you can.
<!--![Screenshot from 2023-06-19 00-01-08](https://github.com/upscayl/upscayl/assets/25067102/09c2945e-b6b6-48d0-84aa-0294e222cb39)-->
![Screenshot from 2023-06-19 00-01-16](https://github.com/upscayl/upscayl/assets/25067102/3f2392c5-db28-4a03-84cb-d79d6dc1c68c)

<!--### Go to Models Database and find a model for ESRGAN/Real-ESRGAN and download the PTH file for it.
![Screenshot from 2023-06-18 23-43-09](https://github.com/upscayl/upscayl/assets/25067102/7877a5b5-124e-4404-9f08-074a65c3c3ad)
![Screenshot from 2023-06-18 23-43-20](https://github.com/upscayl/upscayl/assets/25067102/2c0ba708-85a7-428a-a0b6-496a2ce103a5)
![Screenshot from 2023-06-18 23-43-48](https://github.com/upscayl/upscayl/assets/25067102/8ca5455e-553a-4a51-ba7d-48568f005f31)-->

### Drag and drop "Load Model" under the PyTorch section (orange) onto the canvas.
![Screenshot from 2023-06-18 23-45-01](https://github.com/upscayl/upscayl/assets/25067102/d09d9397-1ba3-490b-8897-62d20bf5704c)

### Select the .pth model you want to convert by clicking the button that says "Click to select a file...".
![Screenshot from 2023-06-18 23-45-14](https://github.com/upscayl/upscayl/assets/25067102/3597598e-3195-406d-bab1-3ab21c933d4a)

### Drag out from the orange dot and release the mouse to see options.
![Screenshot from 2023-06-18 23-45-21](https://github.com/upscayl/upscayl/assets/25067102/02ab9384-1208-42f1-9a7f-badc2375dc85)

### Select "Convert to NCNN" under the PyTorch section (orange).
![Screenshot from 2023-06-18 23-45-29](https://github.com/upscayl/upscayl/assets/25067102/4d14ac6f-fb59-4f2f-8feb-8a451cdb2c78)
![Screenshot from 2023-06-18 23-45-41](https://github.com/upscayl/upscayl/assets/25067102/4a9dc67b-f75d-4cd6-b8d1-9b1aa006f44a)

### Change the Data Type to 'fp16'.
![Screenshot from 2023-06-18 23-45-45](https://github.com/upscayl/upscayl/assets/25067102/80dc6081-1eb1-4cd0-b71c-84d4334ff504)

### Drag out from the NCNN Model node (pink) and release the mouse to see even more options.
![Screenshot from 2023-06-18 23-45-49](https://github.com/upscayl/upscayl/assets/25067102/357baa44-2224-4ac4-85f9-3e71e1243bf4)

### Select "Save Model" under the NCNN section (pink).
![Screenshot from 2023-06-18 23-45-49](https://github.com/upscayl/upscayl/assets/25067102/357baa44-2224-4ac4-85f9-3e71e1243bf4)

### Select an output folder under "Base Directory" and give the model a name under "Param/Bin Name".
![Screenshot from 2023-06-18 23-46-22](https://github.com/upscayl/upscayl/assets/25067102/44b21563-7949-4bee-9a52-bd435494b96a)

### Press the Run button (▶️) on top of the window or press F5 on your keyboard.
![Screenshot from 2023-06-18 23-46-28](https://github.com/upscayl/upscayl/assets/25067102/fb783041-956a-44f5-b536-f950ac4b8c80)

### Your model will now be converted and you'll get 2 files: .bin and a .param
![Screenshot from 2023-06-18 23-49-50](https://github.com/upscayl/upscayl/assets/25067102/0c1fc3c2-1f80-4add-818c-feb4eecfe24d)

### Open the .param file and change the first "input" on the second column and all "input"s (usually 2) in the third column to "data".
![Screenshot from 2023-06-18 23-50-51](https://github.com/upscayl/upscayl/assets/25067102/a0a020ce-107b-4e62-bf2c-3a025c569ee2)

### Save the .param file and copy the .param and .bin file to a folder named 'models'

### Open Upscayl and go to settings -> Add custom models and select your models folder
![Screenshot from 2023-06-18 23-51-52](https://github.com/upscayl/upscayl/assets/25067102/cd3fda25-ca6d-4e9d-a33a-2ee61366cc8a)
![Screenshot from 2023-06-18 23-51-58](https://github.com/upscayl/upscayl/assets/25067102/16f6a401-2130-490a-981d-4487427c146a)

### Your model should now appear in the models list
![Screenshot from 2023-06-18 23-52-03](https://github.com/upscayl/upscayl/assets/25067102/74e0b1cc-2ca1-4f4f-8a2c-9f261009aa2a)

### Happy Upscayling 😄
![Screenshot from 2023-06-18 23-53-45](https://github.com/upscayl/upscayl/assets/25067102/29bdc308-711d-4599-b1b6-ed958440f374)