[the paper](https://www.sciencedirect.com/science/article/pii/S2949719123000432?ref=pdf_download&fr=RR-2&rr=993ae38e3e0c605e)

## Models they were training (more details in _2.2. Transfer learning and fine-tuning_)
* non-contextual word2vec-based models
* 4 BERT models
> * [uncased base BERT](https://huggingface.co/google-bert/bert-base-uncased)
> > * used in 3 different network architectures:
> > > * baseBERT1 (no network adjustment)
> > > * baseBERT2 (2 fully connected layers added in the last layer: 768 -> 64 and 64 -> 1)
> > > * baseBERT3 (3 fully connected layers: 768 -> 128, 128 -> 64, 64 -> 1)
> * [Bio-Clinical BERT](https://huggingface.co/emilyalsentzer/Bio_ClinicalBERT) (no further refinements in network architecture, only fine-tuning for AD detection)
> * [DistilBERT](https://huggingface.co/docs/transformers/en/model_doc/distilbert) (no further refinements in network architecture, only fine-tuning for AD detection)
> * [BioMed-RoBERTa-based](https://huggingface.co/allenai/biomed_roberta_base) (no further refinements in network architecture, only fine-tuning for AD detection)
* GPT-2 small (the paper says it has 117M parameters, but the smallest GPT-2 version I was able to find on HuggingFace was [this one](https://huggingface.co/openai-community/gpt2) with 124M parameters)

## Method of training
* Create a classification model (yes/no Alzheimer's) and a regression model (estimates Mini-Mental Status Examination, MMSE, scores) using leave-one-subject-out, LOSO, cross validation and the unseen data of the ADReSS dataset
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