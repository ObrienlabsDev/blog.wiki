## Efficient Large Language Model (LLM) Customization
- 20240317:0900 San Jose - NVidia GTC24 -
- David Williams SA NVidia
- 

- https://courses.nvidia.com/courses/course-v1:DLI+C-FX-10+V2/course/
- https://nvdam.widen.net/s/tnl8zlxpvg/nvt-new-llm-workshop-datasheet-2975329-web
- https://nvdam.widen.net/s/brxsxxtskb/dli-learning-journey-2009000-r5-web
- https://docs.python.org/3/tutorial/
- Fundamentals of deep learning https://courses.nvidia.com/courses/course-v1:DLI+C-FX-01+V3/
- https://colab.research.google.com/github/NVDLI/notebooks/blob/master/building-a-brain/BuildingABrian.ipynb#scrollTo=boTcxf3jUGum
- https://pytorch.org/tutorials/beginner/basics/intro.html

## Discussion
- understand LoRA https://github.com/microsoft/LoRA
- PEFT - Parameter Efficient Fine Tuning - https://github.com/huggingface/peft
- NEMO
- RAG - DLI lab is 
- 8h https://courses.nvidia.com/courses/course-v1:DLI+S-FX-15+V1/
- 1h https://courses.nvidia.com/courses/course-v1:NVIDIA+S-FX-16+v1/

### PEFT
- labeled data generation for a 7B model from a 70B model (better answers) - to fine tune the 7B - ~200-1000 examples

### RAG - Retrieval Augmented Generated
- RAG with PEFT
- lying/halucination handling
- vector DB
- Post training time questions - guardrails

## Start Notebook
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/6541d2bd-6742-473f-aab8-a11fffc46685)
- relaunch
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/4ec5fa04-09bf-4644-bdd9-e2240c4a56fa)

![image](https://github.com/ObrienlabsDev/blog/assets/24765473/12152141-c1c4-40fc-a282-9bff5fa04d9d)

## NEMO
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/14075ee0-0baf-4549-91a6-cd3bbd45e48a)



```
import os

from nemollm.api import NemoLLM
from llm_utils.nemo_service_models import NemoServiceBaseModel

api_key = os.getenv('NGC_API_KEY')
api_host = os.getenv('API_HOST')

response = conn.list_models()
models = {}

for model in response['models']:
    name = model.get('name')
    features = model.get('features')
    models[name] = features

models
{'gpt-43b-002-lora': {'support_lora_tuning': True},
 'gpt-8b-000-lora': {'support_lora_tuning': True},
 'gpt5b': {},
 'nemotron-3-22b-base-32k': {},
 'nemotron-3-22b-base-4k': {},
 'nemotron-3-8b-base-4k': {'support_ptuning': True},
 'gpt-8b-000': {'support_ptuning': True},
 'gpt20b': {'support_ptuning': True},
 'gpt-43b-001': {},
 'gpt-43b-002': {'support_ptuning': True},
 'gpt-43b-905': {'chat_compatible': True, 'steer_lm': True},
 'land-rover-car-manual-001': {},
 'nvit-ft-001': {},
 'llama-2-70b-chat-hf': {'chat_compatible': True},
 'llama-2-70b-hf': {'support_ptuning': True},
 'llama-2-70b-steerlm-chat': {'chat_compatible': True, 'steer_lm': True}}

from llm_utils.models import Models, PtuneableModels, LoraModels
gpt8b: gpt-8b-000
gpt20b: gpt20b
gpt43b_2: gpt-43b-002
gpt43b: gpt-43b-001
llama70b_chat: llama-2-70b-chat-hf
llama70b: llama-2-70b-hf

response = conn.generate(
    model='gpt-43b-001',
    prompt='Tell me about parameter efficient fine-tuning.'
)
print(response)
{'text': ' Fine-tuning is a technique used to adapt a model to a new task. The idea is to use the model as', 'cumlogprobs': -14.868433, 'prompt_labels': [{'class_name': 'nontoxic', 'score': 0.9941823}], 'completion_labels': [{'class_name': 'nontoxic', 'score': 0.9869595}]}

llm.generate('Tell me about large language models.', return_type='stream')

```
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/fb8339d1-e232-47ff-84dd-2803a8921edd)




