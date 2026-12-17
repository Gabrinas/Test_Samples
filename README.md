The audio generated for fifty (50) test samples by the spectrogram-based and discrete-based audio generation experiments is contained in this repository.
The spectrogram-based audio generation uses a spectrogram-plus-audio pair fed as input to a HiFi-GAN vocoder.
For the discrete-based audio generation, three different discrete unit models were experimented with: (1) HuBERT, (2) wav2vec 2.0, and (3) WavLM.
Each of their discrete unit-plus-audio pairs was fed into a HiFi-GAN vocoder.
All experiments involved fine-tuning the respective vocoders, starting from pretrained checkpoints. 
All experiments were carried out on the GC_ENYOR (Now BENYO-S2ST-Corpus-R1-2026) dataset.
