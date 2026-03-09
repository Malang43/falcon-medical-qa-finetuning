# Falcon 7B Medical QA Fine-Tuning

This project fine-tunes the Falcon-7B-Instruct model using QLoRA on the MedMCQA dataset.

## Model
tiiuae/falcon-7b-instruct

## Dataset
MedMCQA (medical question answering dataset)

## Techniques Used
- QLoRA
- 4-bit quantization (bitsandbytes)
- PEFT LoRA adapters
- HuggingFace Transformers

## Training Setup
- max_steps = 40 (for testing)
- batch_size = 1
- gradient_accumulation = 16
- max_length = 256

## Environment
Google Colab GPU

## Files
- falcon_medical_finetuning.ipynb → Training notebook
