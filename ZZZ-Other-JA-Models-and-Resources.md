We'll just use this to track some of the more interesting Japanese releases and write-ups we come across:

## 2023-12-21 Nekomata
Rinna has released new Qwen-based models (150K Qwen tokenizer, +66B token pre-training). Based on how strong Qwen-14B Chat was, interested to see how this tune compares:
* Tweet: https://twitter.com/rinna_research/status/1737648832345989428
* Announcement: https://rinna.co.jp/news/2023/12/20231221.html
* Collection: https://huggingface-co.translate.goog/collections/rinna/nekomata-6582b5134ee85531becbb9a9
* Benchmarks: https://rinnakk.github.io/research/benchmarks/lm/index.html
* Instruct model uses a mix of stuff (included mistranslations): https://huggingface.co/rinna/nekomata-14b-instruction

## 2023-12-19 Swallow
* Site: https://tokyotech-llm.github.io/
* Announcement: https://tokyotech-llm.github.io/swallow-llama
* Technical Writeup: https://zenn.dev/tokyotech_lm/articles/d6cb3a8fdfc907

* Tokenizer extension to 43176 (I believe that %64 would be better for perf)
* 100B continued pretrain
* Instruct models are using the same mistranslations, I've run [JA MT-Bench](https://github.com/AUGMXNT/shisa/wiki/Evals-:-JA-MT%E2%80%90Bench) results that show expected performance
* I've created the [appropriate chat_template for their instruct format](https://huggingface.co/tokyotech-llm/Swallow-7b-instruct-hf/discussions/2)

## 2023-12-18 Kobata-Recipes
Kazuki Fujii (who worked on training Swallow) published their PEFT, FSDP, PEFT+FSDP recipes. (Aside: FSDP still maybe degrades Mistral so better to use DeepSpeed or for small tunes, Unsloth)
* https://medium.com/@kaz.tokyo.tech20/kotoba-recipes-library-5-minutes-to-start-llama-2-continual-learning-5f95c244a566
* https://github.com/kotoba-tech/kotoba-recipes

## 2023-12-14 DeepSpeed Writeup
So, more useful for Japanese native speakers, but fun code+animated diagrams explaining some DeepSpeed stuff: https://zenn.dev/turing_motors/articles/d00c46a79dc976