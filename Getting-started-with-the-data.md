## Data split

The training data gets split into train and test sets for cross-validation (80/20 %).
Quick visualization to confirm target class distribution in both sets:

![Train/test class distribution](https://raw.githubusercontent.com/akutin/kaggle-otto-product/master/img/dataSplit.png)

## H<sub>2</sub>O with R

Install the engine in R and load the library

    install.packages("h2o")
    library(h2o)

Start H<sub>2</sub> server:

    h2o.init(ip = "localhost", port = 54321, startH2O = TRUE, nthreads = -1)

Load data from R to H<sub>2</sub>O:

    train.h2o <- as.h2o(train)



