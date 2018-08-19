These are instructions for generating a Deepbinner model using your own reads.

Some reasons you might want to train your own models:
* You use a sequencing/barcoding kit other than the ones covered by Deepbinner's pre-trained models.
* You have a very particular use case (e.g. only barcodes 1–4).

One important prerequisite: [TensorFlow running on a GPU](https://www.tensorflow.org/install/install_linux#tensorflow_gpu_support)! While a GPU is a nice perk when classifying reads with Deepbinner, it is pretty much a necessity for training a Deepbinner model. While you _could_ train a model using a CPU, it would likely take _far_ too long to finish.
