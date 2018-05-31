As a part of doing Initial evaluation I have trained the currently existing model with a parameter of 120000 epochs and monument_300.

`sh train.sh data/monument_300 120000`.

The resultant Blue Accuracy was found to be 29.5(Latest commit) and ~70 for initial version(According to the paper [here](https://www.researchgate.net/publication/324482598_Generating_a_Large_Dataset_for_Neural_Question_Answering_over_the_DBpedia_Knowledge_Base)).

Here is a glimpse of BLEU Accuracy value obtained for the latest version.

![Image](https://user-images.githubusercontent.com/20192294/40138811-6d1c84a2-596b-11e8-8e82-8477fc30f4b9.png)

The values of BLEU accuracy changed with different epochs as follows:

120k epochs - 29.5

12k epochs - 75.2

36k epochs - 76.8