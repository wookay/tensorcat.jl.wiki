* https://www.tensorflow.org/versions/master/get_started/os_setup.html

```
# Mac OS X, GPU enabled, Python 3.4 or 3.5:
$ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/mac/gpu/tensorflow-0.10.0rc0-py3-none-any.whl
Install TensorFlow:

# Python 3
$ sudo pip3 install --upgrade $TF_BINARY_URL
```


### wavenet

```
git clone git@github.com:ibab/tensorflow-wavenet.git
cd tensorflow-wavenet
wget http://homepages.inf.ed.ac.uk/jyamagis/release/VCTK-Corpus.tar.gz
tar xvzf VCTK-Corpus.tar.gz
python3 train.py
```