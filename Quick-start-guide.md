## Setup the environment

As this layer depends on the Freescale/NXP BSP we can utilize the base setup
from there.

### Repo tool

Create directory for repo

```sh
mkdir ${HOME}/bin
```

Fetch the repo script

```sh
curl http://commondatastorage.googleapis.com/git-repo-downloads/repo > ${HOME}/bin/repo
```

Set the executable bit

```sh
chmod a+x ${HOME}/bin/repo
```

You should also add the following to your .bashrc or equivalent, for convenience.

```sh
PATH=${PATH}:~/bin
```


### Setup enviroment and start baking

Create directory where you want to store the environment and change the shell
to that location:

```bash
mkdir coral && cd coral
```

Initialize repo manifest:

```bash
repo init -u https://github.com/Freescale/fsl-community-bsp-platform -b master
```

Fetch layers in manifest:

```bash
repo sync
```

Clone `meta-clang`:

```bash
git clone https://github.com/kraj/meta-clang.git sources/meta-clang -b master
```

Clone `meta-coral`:

```bash
git clone https://github.com/mirzak/meta-coral.git sources/meta-coral -b master
```

Setup the environment:

```bash
MACHINE=coral-dev DISTRO=fslc-xwayland source ./setup-environment build
```

Add the `meta-clang` layer to bblayers.conf:

```bash
echo 'BBLAYERS += "${BSPDIR}/sources/meta-clang"' >> conf/bblayers.conf
```

Add the `meta-coral-bsp` layer to bblayers.conf:

```bash
echo 'BBLAYERS += "${BSPDIR}/sources/meta-coral/meta-coral-bsp"' >> conf/bblayers.conf
```

## Build and test base setup

Add `python3-edgetpu-examples` to your build:

```
echo 'IMAGE_INSTALL_append = "python3-edgetpu-examples"' >> conf/local.conf
```

Start the build:

```bash
bitbake core-image-base
```

On the device now you can run the following.

Go to the examples directory:

```bash
cd /usr/share/edgetpu/examples
```

Run the `classify_image.py` examples:

```bash
python3 classify_image.py \
    --model models/mobilenet_v2_1.0_224_inat_bird_quant_edgetpu.tflite \
    --label models/inat_bird_labels.txt \
    --image images/parrot.jpg

python3 classify_image.py \
    --model models/mobilenet_v2_1.0_224_inat_bird_quant_edgetpu.tflite \
    --label models/inat_bird_labels.txt \
    --image images/owl.jpg

python3 classify_image.py \
    --model models/mobilenet_v1_1.0_224_quant.tflite \
    --label models/imagenet_labels.txt \
    --image images/hot_dog.jpg
```

## Build with demo layer

**The example application provided by Coral currently do not work in a OE/Yocto
built environment. See https://github.com/mirzak/meta-coral/issues/29 and
https://github.com/mirzak/meta-coral/issues/26 fore more information.**

Add the `meta-coral-demo` layer to bblayers.conf:

```bash
echo 'BBLAYERS += "${BSPDIR}/sources/meta-coral/meta-coral-demo"' >> conf/bblayers.conf
```

Build the demo image:

```bash
bitbake coral-demo-image
```

On the device now you can run the following.

Go to the examples directory:

```bash
cd /usr/share/edgetpu/examples
```

This demo detects 1,000 different objects shown to the camera. Assumes that an
USB camera is used, the `--source` argument can be omitted if using the Coral
Camera.

```bash

# Display on monitor
edgetpu_classify \
    --source /dev/video1:YUY2:1920x1080:30/1 \
    --model models/mobilenet_v2_1.0_224_quant_edgetpu.tflite \
    --labels models/imagenet_labels.txt

# Display on web stream
edgetpu_classify_server \
    --source /dev/video1:YUY2:1920x1080:30/1 \
    --model models/mobilenet_v2_1.0_224_quant_edgetpu.tflite \
    --labels models/imagenet_labels.txt
```

This demo identifies the location of faces. Assumes that an USB camera is used,
the `--source` argument can be omitted if using the Coral Camera.

```bash
# Display on monitor
edgetpu_detect \
    --source /dev/video1:YUY2:800x600:24/1  \
    --model models/mobilenet_ssd_v2_face_quant_postprocess_edgetpu.tflite

# Display on web stream
edgetpu_detect_server \
    --source /dev/video1:YUY2:800x600:24/1  \
    --model models/mobilenet_ssd_v2_face_quant_postprocess_edgetpu.tflite
```

For a video demo of the Edge TPU performance, run the following command from
the Dev Board terminal:

```bash
# Display on monitor
edgetpu_demo --device

# Display on web stream
edgetpu_demo --stream
```
