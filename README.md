# Here is the project of ISDN3000C lab8.

# Package Requirement
- For Windows(Have GPU/CUDA)  ,use `pip install -r CUDA_requirement.txt` for the most package download, and install CUDA ,torch and pytorchvision by your CUDA version(You need to uninstall them firstly if you had installed package by `pip install -r CUDA_requirement.txt` ).
- For MacOs , use `pip install -r Mac_requirement`.
- If you use other device, please change the all variables who use 'mps' into 'cpu'.

# File Introduction:
- lab08.ipynb: includes the whole code
- best_food_model.pth: the CNN model for Chapter 2.
- best_food_transfer_model.pth ： the resnet18 model with parameters of (epoches:15,batch size=32), and accuracy is 76.96%.
- best_food_transfer_model_30epoches.pth: the resnet18 model with parameters of (epoches:30, batch size=40), and accuracy is 79.1%.
- best_food_vit_model.pth(Removed because the too large file can't be pushed into Github):ViT model with 4 epoches and 32 batch size.
- FINAL REPORT1: FINAL REPORT1
- FINAL REPORT2: FINAL REPORT2
- FINAL REPORT3: FINAL REPORT3
- CUDA_requirements.txt:Package Requirements for CUDA.
- Mac_requirements.txt:Package Requirements for Mac.

# How to execute this file
- For Chapter 1 and 2 , please make a directory named `data1`(put your test image searched online) for prediction.
- For Chapter 3, firstly, make a directory named `data` , and put the dataset `Food101` in. 
# Notice: 
- In my python IDLE, I something can't use insert ✓ and • for order, so I use - instead.
- I disable the download option in datasets.Food101(), if you don't put your data into ./data folder, please set the `download=true`.
- you can change the the value of `best_model_path` which original is "./best_food_transfer_model.pth" into "./best_food_transfer_model_30epoches.pth" to test the highest accuracy.
- I have comment all the content about ViT model and further ensemble model due to can't upload the ViT model.