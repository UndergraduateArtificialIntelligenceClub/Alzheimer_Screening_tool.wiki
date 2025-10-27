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


## Final result