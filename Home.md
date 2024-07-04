# Shisa Project Documentation

Here we publish ongoing notes for Shisa, our attempt to efficiently train better open-source performing JA/EN bilingual general-purpose chat models.

*We are currently in the process of publishing more, so check back soon*
## Releases
* [2024-05 shisa-v1 ablations](https://huggingface.co/collections/shisa-ai/shisa-v1-6653646c420092799dea0f86) - WIP - the Llama 3 ones are quite good
* [shisa-gamma-7b-v1](https://huggingface.co/augmxnt/shisa-gamma-7b-v1) - a non-tokenizer extended model based off of the [Japanese Stable LM Base Gamma 7B](https://huggingface.co/stabilityai/japanese-stablelm-base-gamma-7b), that ended up being quite strong (sitting at the top of JP open models on the [Nejumi LLM Leaderboard](https://wandb.ai/wandb-japan/llm-leaderboard/reports/Nejumi-LLM-Leaderboard-Evaluating-Japanese-Language-Proficiency--Vmlldzo2MzU3NzIy) for months)
* [shisa-7b-v1](https://huggingface.co/augmxnt/shisa-7b-v1) - first version of our fine-tuned general chat model
  * [shisa-7B-v1-AWQ](https://huggingface.co/TheBloke/shisa-7B-v1-AWQ) - AWQ quants courtesy of @TheBloke
  * [shisa-7B-v1-GPTQ](https://huggingface.co/TheBloke/shisa-7B-v1-GPTQ) - GPTQ quants courtesy of @TheBloke
  * [shisa-7b-v1-gguf](https://huggingface.co/mmnga/shisa-7b-v1-gguf) - GGUF quants courtesy of @mmnga who had a fancy custom convert.py that works around [llama.cpp's BPE issues](https://github.com/ggerganov/llama.cpp/issues/4360)
* [shisa-base-7b-v1](https://huggingface.co/augmxnt/shisa-base-7b-v1) - our base model w/ an extended tokenizer and additional JA pre-training
* [shisa-pretrain-en-ja-v1](https://huggingface.co/datasets/augmxnt/shisa-pretrain-en-ja-v1) - our pre-training data set
* [ultra-orca-boros-en-ja](https://huggingface.co/datasets/jondurbin/ultra-orca-boros-en-ja) - a synthetically generated, machine-translated, programmatically validated JA/EN fine-tuning dataset
* [shisa-en-ja-dpo-v1](https://huggingface.co/datasets/augmxnt/shisa-en-ja-dpo-v1) - Small subset of DPO pairs from ultrafeedback, along with JA DPO pairs using GPT-4 generated items as the chosen value, and outputs from our preliminary 7b model as the rejected values
* [Shisa repository](https://github.com/AUGMXNT/shisa) - this includes our translation, dataset generation, training, and evaluation code

## Notes
* 2024-03-21 [Sakana.ai](https://sakana.ai/) used our [shisa-gamma-7b-v1](https://huggingface.co/augmxnt/shisa-gamma-7b-v1) model as the base JA LLM for their exciting [Evolutionary Model Merge](https://sakana.ai/evolutionary-model-merge/) work and all their "Evo" models. Be sure to check out the paper, [Evolutionary Optimization of Model Merging Recipes](https://huggingface.co/papers/2403.13187)
* 2024-01-15 Congrats to Lightblue on their recent [Karasu/Qarasu model release](https://www.lightblue-tech.com/2024/01/15/20240115_news/) - the 7B builds off of shisa-7b-v1 and both incorporate a subset of our ultra-orca-boros training set. See also Peter Devine's recent writeups ([EN](https://note.com/peter_lightblue/n/ne08a7c8cc47a)/[JA](https://note.com/peter_lightblue/n/n2def04ca0d30))
* 2023-12-09 [npaka](https://note.com/npaka/) shares instructions on getting Shisa 7B running on Google Colab (JA): [Google Colab で Shisa 7B を試す](https://note.com/npaka/n/n24c44bc4bfd6)
* 2023-12-04 [A Review of Public Japanese Training Sets](A-Review-of-Public-Japanese-Training-Sets) - our review of existing datasets we found and our analysis of the data quality of some of the most commonly used instruct tuning datasets

---
## Shi-chan and Sa-chan/シーちゃんとサーちゃん
![Shi-chan and Sa-chan/シーちゃんとサーちゃん](media/shisa.webp)
