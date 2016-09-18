* https://www.tensorflow.org/versions/master/get_started/os_setup.html

 * python 2.7
```
$ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/mac/cpu/tensorflow-0.10.0rc0-py2-none-any.whl
$ pip install --ignore-installed --upgrade $TF_BINARY_URL
```

 * python 3
```
$ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/mac/gpu/tensorflow-0.10.0rc0-py3-none-any.whl
Install TensorFlow:
$ sudo pip3 install --upgrade $TF_BINARY_URL
```


### wavenet

```
$ git clone git@github.com:ibab/tensorflow-wavenet.git
$ cd tensorflow-wavenet
$ wget http://homepages.inf.ed.ac.uk/jyamagis/release/VCTK-Corpus.tar.gz
$ tar xvzf VCTK-Corpus.tar.gz
$ python3 train.py
```


* tflearn spiral.ipynb
 - https://github.com/tflearn/tflearn/tree/master/examples/notebooks