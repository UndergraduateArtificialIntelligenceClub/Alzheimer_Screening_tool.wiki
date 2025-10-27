[the paper](https://www.sciencedirect.com/science/article/pii/S2949719123000432?ref=pdf_download&fr=RR-2&rr=993ae38e3e0c605e)

## Models they were training (more details in _2.2. Transfer learning and fine-tuning_)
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
* Used the ADReSS dataset to create a classification model (yes/no Alzheimer's) and a regression model (estimates Mini-Mental Status Examination, MMSE, scores using leave-one-subject-out cross validation and the unseen data of the ADReSS dataset)
> * Output for classification model: 1 for AD, 0 otherwise
> * Output for regression model: MMSE score

For BERT:
* Tokenized sentences = input, [CLS] summary for each sentence is passed to the last layer
* Classification model uses a sigmoid activation function to turn [CLS] into a probability (0-1) where 0.5 is the threshold between Alzheimer's and Non-Alzheimer's classes
* Regression model uses a rectified linear unit (ReLU) activation function on the [CLS]


for GPT-2:

## Final result

can you explain this paragraph? "For both the classification and regression schemes, sentences from each participant’s transcript are tokenized and used as input. The output is either 1 for AD and 0 otherwise in the classification task, or the MMSE score for the regression task. The final hidden state corresponding to the first special token ([CLS]) in the transcript, which summarizes the information across all tokens using the self-attention mechanism in BERT, is used as the aggregate representation and passed to the last layer. For the classification task, the last layer is accompanied by a sigmoid activation function, while for the regression task, the output is coupled with a rectified linear unit (ReLU) activation function. The aggregation of all sentences is computed as the average of the output values. A threshold of 0.5 is used as the boundary for the AD or Non-AD class in the classification task, while the arithmetic average is used for the regression task."