# Links
- oftec site
    - http://oftec.dynns.com:8888/tree

- Environment 
    - https://github.com/udacity/CarND-Term1-Starter-Kit

- Udacity-[SDCND](Self Driving Car Nano Degree)
    - https://github.com/HidetoKimura/carnd_traffic_sign_classifier
    - https://github.com/HidetoKimura/carnd_behavior_cloning
    - https://github.com/HidetoKimura/carnd_vehicle_detection

# CNN History
  - LeNet
  - AlexNet
  - VGG
  - GoogLeNet(Inception)
  - ResNet

# Transfer Learning
 - AlexNet
~~~
git clone https://github.com/udacity/CarND-Alexnet-Feature-Extraction
wget https://d17h27t6h515a5.cloudfront.net/topher/2016/October/580a829f_train/train.p
wget https://d17h27t6h515a5.cloudfront.net/topher/2016/October/580d880c_bvlc-alexnet/bvlc-alexnet.npy

python imagenet_inference.py
python traffic_sign_inference_solution.py 
python train_feature_extraction_solution.py 
~~~
- VGG/GoogLeNet(Inception)/ResNet
~~~
git clone https://github.com/udacity/CarND-Transfer-Learning-Lab
cd CarND-Transfer-Learning-Lab/
wget https://d17h27t6h515a5.cloudfront.net/topher/2016/November/5834b432_vgg-100/vgg-100.zip
wget https://d17h27t6h515a5.cloudfront.net/topher/2016/November/5834b634_resnet-100/resnet-100.zip
wget https://d17h27t6h515a5.cloudfront.net/topher/2016/November/5834b498_inception-100/inception-100.zip

unzip vgg-100.zip 
unzip inception-100.zip 
unzip resnet-100.zip 
source activate carnd-term1
python feature_extraction_solution.py --training_file vgg_cifar10_100_bottleneck_features_train.p --validation_file vgg_cifar10_bottleneck_features_validation.p
~~~

# Deep Learning論文百選
  - http://qiita.com/sakaiakira/items/9da1edda802c4884865c

