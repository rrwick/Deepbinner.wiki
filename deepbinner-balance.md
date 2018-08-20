```
usage: deepbinner balance [-h] [--barcodes BARCODES]
                          [--random_signal RANDOM_SIGNAL]
                          training_data [training_data ...]

Select balanced training set

positional arguments:
  training_data            Files of raw training data produced by the prep
                           command

optional arguments:
  -h, --help               show this help message and exit
  --barcodes BARCODES      A comma-delimited list of which barcodes to include
                           (default: include all barcodes)
  --random_signal RANDOM_SIGNAL
                           This many random signals will be added to the output
                           as no-barcode training samples (expressed as a
                           multiple of the balanced per-barcode count, default:
                           1.0)
```