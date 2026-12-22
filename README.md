If I double the number of CPU threads allocated to a language model, will I get the first token sooner? And will I get more tokens per second?

During my internship, I got to measure both, along with memory usage, for different levels of quantisation. What I particularly enjoy about machine learning is how often such questions bring me back to computer architecture.

## A few projects

I had 4 GB of GPU memory on my laptop to [fine-tune EfficientNet-B3](https://github.com/Mahmoud-ABK/finetune-efficientnetb3-low-vram). In [my article on GPU memory optimisation](https://www.linkedin.com/pulse/optimizing-gpu-memory-3-techniques-efficient-local-ben-abdelkader-7z99e/), I explain how I used mixed precision and accumulated gradients over several small batches before updating the weights.

While working on [reviewer assignment for Arabic journals](https://github.com/Mahmoud-ABK/AutoReview-NLP-Arabic), I came across authors with very similar names. I used cosine similarity to compare their publication profiles across more than 1,600 papers.

In "[Sentinelle](https://github.com/Mahmoud-ABK/fire-monitoring-pipeline-sentinelle)", several satellite detections can correspond to the same fire. I update the centre with each new pair of coordinates, using the previous average and the detection count instead of going through all the coordinates again.

## Notes and current interests

I keep my notes on mathematics, machine learning and Linux in an Obsidian vault I call "MuLearning". I have published some of them, including notes on [Python environments and plotting](https://mahmoud-abk.github.io/mmu-vault-beyond-basic-python/summary.html) and [LaTeX](https://mahmoud-abk.github.io/mmu-vault-auxiliary-tools/Introduction).

I am currently keen on understanding how Linux schedules inference workloads and when it makes sense to distribute a model across several machines.

You can reach me on [LinkedIn](https://www.linkedin.com/in/mahmoud-ben-abdelkader/).
