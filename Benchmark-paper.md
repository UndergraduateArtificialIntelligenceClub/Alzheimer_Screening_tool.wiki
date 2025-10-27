[the paper](https://www.sciencedirect.com/science/article/pii/S2949719123000432?ref=pdf_download&fr=RR-2&rr=993ae38e3e0c605e)

## Models they were training (more details in _2.2. Transfer learning and fine-tuning_)
* 4 BERT models
> * uncased base BERT
> > * used in 3 different network architectures:
> > > * baseBERT1 (no network adjustment)
> > > * baseBERT2 (2 fully connected layers added in the last layer: 768 -> 64 and 64 -> 1)
> > > * baseBERT3 (3 fully connected layers: 768 -> 128, 128 -> 64, 64 -> 1)
> * Bio-Clinical BERT (no further refinements in network architecture asides from fine-tuning for AD detection)
> * DistilBERT
> * BioMed-RoBERTa-based
* GPT-2 small

## Method of training

## Final result