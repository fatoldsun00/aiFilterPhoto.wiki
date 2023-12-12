# Features

- Can use image create date
- Edit name and meta data in batch from chat

# TODO

## General

- dev from scratch or use of a framework (Autogen, langchain)
- [ ] Select a framework
- [ ] img dataset
- [ ] img caption for fine tunning dataset
- looking for save vectorStore and loader
- Study how speed up generation (not reload llm when hot reload, etc.)
-> make a fastpi sqeuleton to keep llm in memory and not reload on hot reload
- Dive deep use gpu and cpu 
- test different models, look at the speed / accurency
- Study major vectorstore

## Img2txt

- Look at lavis https://opensource.salesforce.com/LAVIS/latest/intro.html framework to develop / fine tune and benchmarks
- search models for img2txt (i.e BLIP)
- fine-tune img2txt with personnal set of photos
- save information (into metadata ?)
- [ ] Select which model to use
- [ ] Test fine tune efficient
- [ ] Make a script to process a folder

## Extra data

- Even with fine-tune we need more information about subject in photos. By example i would like to filter like this
"give me all photo with my dad".  

## Interrogate LLM

- [ ] Study if it's revelant to ask to LLM or if it's better to make an oldschool script (or an oldschool script which fallback to LLM asking)
- [ ] Study different open source LLM, make pros and cons (chatGPT4ALL, llama, Mosaic, ...)
- [ ] How to aggregate the photo's information as a context for LLM (this is related to bullet point below)
- [ ] Study how to make LLM request (create sql on the fly ? vectorStore method ? Or simply aggregate photo blip information into one context, 
meanwhile this could easily fail into a window context overflow)
- [ ] Write good pre-prompt

## Graphical interface

- [ ] Study need
- [ ] Select which framework (see gradio ? vue ? python ?)
- [ ] Analyse field and workflow


# Ressources

## IMG2TXT
- [BLIP](https://github.com/fatoldsun00/aiFilterPhoto/wiki/BLIP)
- [Fine tune BLIP](https://colab.research.google.com/drive/1lbqiSiA0sDF7JDWPeS0tccrM85LloVha?usp=sharing#scrollTo=6P3-u0eRxmsa)

## LLM
- https://github.com/nomic-ai/gpt4all

