[the paper](https://www.sciencedirect.com/science/article/pii/S2949719123000432?ref=pdf_download&fr=RR-2&rr=993ae38e3e0c605e)

## Models they were training
* uncased base BERT
> * baseBERT1 (no network adjustment)
> * baseBERT2 (2 fully connected layers added in the last layer: 768 -> 64 and 64 -> 1)
> * baseBERT3 (3 fully connected layers: 768 -> 128, 128 -> 64, 64 -> 1)
* For all other BERT models they didn't change anything about the network architecture. They just fine-tuned them for Alzheimer's detection. 
* Compared the performance of all these models to non-contextual word2vec-based models, but since our project is using BERT, the rest of the presentation will focus on that.

## Method of training
* Created a classification model to detect the presence of Alzheimer's and a regression model to estimate scores on Mini-Mental Status Examinations or MMSEs
* 

using leave-one-subject-out, LOSO, cross validation and the unseen data of the ADReSS dataset
> * Output for classification model: 1 for AD, 0 otherwise
> * Output for regression model: MMSE score

* Tokenized sentences = input
* For BERT, [CLS] token's final hidden state for each sentence is passed to the last layer as a summary of the sentence. For GPT-2, use the last token's hidden state as the summary that is passed to the last layer. All other aspects are the same.
* Classification model uses a sigmoid activation function to turn the summary ([CLS] summary or last token's hidden state) into a probability (0-1) where 0.5 is the threshold between Alzheimer's and Non-Alzheimer's classes
* Regression model uses a rectified linear unit (ReLU) activation function on the summary
* For each sentence in the transcript, the model gets a probability (classification) and score (regression), so after going through all the sentences, it averages the probabilities and averages the score to get a final probability and MMSE score.

## Final result
**LOSO performance in classification task:**
* Among the pre-trained models, Bio-Clinical BERT and DistilBERT have similar accuracy and harmonic score, but since sensitivity is important in Alzheimer's detection, they decided that Bio-Clinical BERT was the best performer overall.
> * This was validated when Bio-Clinical BERT had better classification performance on unseen test data.

**Regression:** 
* DistilBERT performed best among all pre-trained models, but the overall performance of the fine-tuned models were not that great, so they didn't evaluate its performance on the test set.