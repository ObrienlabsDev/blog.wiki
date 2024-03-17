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

## 2 - PubMedQA : PEFT Essentials

- PubMedQA Data: In this notebook you will explore the PubMedQA dataset which will serve as the basis for customization experiments in this section.
- PubMedQA With Zero-Shot Prompts: In this notebook you will obtain zero-shot baseline performances for several LLMs on the PubMedQA question answering task.
- PubMedQA With Few-Shot Prompts: In this notebook you continue establishing a baseline on PubMedQA before performing PEFT, but this time with few-shot prompting.
- P-tuning Simplified: In this notebook you will learn how the PEFT technique p-tuning works.
- Data for P-tuning: In this notebook you will prepare the PubMedQA data for use in p-tuning.
- P-tune on PubMedQA: In this notebook you will p-tune 3 NeMo GPT models for the PubMedQA question answering task.
- Evaluate P-tuning: In this notebook you will evaluate the performance of the 3 p-tuned GPT models on the PubMedQA question answering task.
- LoRA Simplified: In this notebook you will learn how the PEFT technique LoRA works.
- LoRA for PubMedQA: In this notebook you perform LoRA fine-tuning for the PubMedQA question answering task.

https://users.cs.duke.edu/~bdhingra/papers/pubmedqa.pdf
https://pubmedqa.github.io/

```
import json
import random
from itertools import islice

!rm -rf pubmedqa
!git clone https://github.com/pubmedqa/pubmedqa

pubmed_data = json.load(open('pubmedqa/data/ori_pqal.json'))

for id, info in islice(pubmed_data.items(), 1):
    print(info)

# formatted samples
possible_answers = {'yes', 'no', 'maybe'}
for sample in pubmed_data.values():
    if not len(possible_answers):
        break
    label = sample['final_decision']
    if label in possible_answers:
        possible_answers.remove(label)

        print('CONTEXTS\n--------\n')
        for context_label, context in zip(sample['LABELS'], sample['CONTEXTS']):
            print(f"{context_label}: {context}\n")
        print(f'QUESTION: {sample['QUESTION']}\n')
        print(f'LABEL: {label}')
        print('\n---\n')


CONTEXTS
--------

BACKGROUND: Programmed cell death (PCD) is the regulated death of cells within an organism. The lace plant (Aponogeton madagascariensis) produces perforations in its leaves through PCD. The leaves of the plant consist of a latticework of longitudinal and transverse veins enclosing areoles. PCD occurs in the cells at the center of these areoles and progresses outwards, stopping approximately five cells from the vasculature. The role of mitochondria during PCD has been recognized in animals; however, it has been less studied during PCD in plants.

RESULTS: The following paper elucidates the role of mitochondrial dynamics during developmentally regulated PCD in vivo in A. madagascariensis. A single areole within a window stage leaf (PCD is occurring) was divided into three areas based on the progression of PCD; cells that will not undergo PCD (NPCD), cells in early stages of PCD (EPCD), and cells in late stages of PCD (LPCD). Window stage leaves were stained with the mitochondrial dye MitoTracker Red CMXRos and examined. Mitochondrial dynamics were delineated into four categories (M1-M4) based on characteristics including distribution, motility, and membrane potential (ΔΨm). A TUNEL assay showed fragmented nDNA in a gradient over these mitochondrial stages. Chloroplasts and transvacuolar strands were also examined using live cell imaging. The possible importance of mitochondrial permeability transition pore (PTP) formation during PCD was indirectly examined via in vivo cyclosporine A (CsA) treatment. This treatment resulted in lace plant leaves with a significantly lower number of perforations compared to controls, and that displayed mitochondrial dynamics similar to that of non-PCD cells.

QUESTION: Do mitochondria play a role in remodelling lace plant leaves during programmed cell death?

LABEL: yes

---

CONTEXTS
--------

BACKGROUND: Assessment of visual acuity depends on the optotypes used for measurement. The ability to recognize different optotypes differs even if their critical details appear under the same visual angle. Since optotypes are evaluated on individuals with good visual acuity and without eye disorders, differences in the lower visual acuity range cannot be excluded. In this study, visual acuity measured with the Snellen E was compared to the Landolt C acuity.

PATIENTS AND METHODS: 100 patients (age 8 - 90 years, median 60.5 years) with various eye disorders, among them 39 with amblyopia due to strabismus, and 13 healthy volunteers were tested. Charts with the Snellen E and the Landolt C (Precision Vision) which mimic the ETDRS charts were used to assess visual acuity. Three out of 5 optotypes per line had to be correctly identified, while wrong answers were monitored. In the group of patients, the eyes with the lower visual acuity, and the right eyes of the healthy subjects, were evaluated.

RESULTS: Differences between Landolt C acuity (LR) and Snellen E acuity (SE) were small. The mean decimal values for LR and SE were 0.25 and 0.29 in the entire group and 0.14 and 0.16 for the eyes with strabismus amblyopia. The mean difference between LR and SE was 0.55 lines in the entire group and 0.55 lines for the eyes with strabismus amblyopia, with higher values of SE in both groups. The results of the other groups were similar with only small differences between LR and SE.

QUESTION: Landolt C and snellen e acuity: differences in strabismus amblyopia?

LABEL: no

---

CONTEXTS
--------

AIMS: Emergency surgery is associated with poorer outcomes and higher mortality with recent studies suggesting the 30-day mortality to be 14-15%. The aim of this study was to analyse the 30-day mortality, age-related 30-day mortality and 1-year mortality following emergency laparotomy. We hope this will encourage prospective data collection, improvement of care and initiate strategies to establish best practice in this area.

METHODS: This was a retrospective study of patients who underwent emergency laparotomy from June 2010 to May 2012. The primary end point of the study was 30-day mortality, age-related 30-day mortality and 1-year all-cause mortality.

RESULTS: 477 laparotomies were performed in 446 patients. 57% were aged<70 and 43% aged>70 years. 30-day mortality was 12, 4% in those aged<70 years and 22% in those>70 years (p<0.001). 1-year mortality was 25, 15% in those aged under 70 years and 38% in those aged>70 years (p<0.001).

QUESTION: 30-Day and 1-year mortality in emergency general surgery laparotomies: an area of concern and need for improvement?

LABEL: maybe

---

# split data
# Load the JSON data
with open('pubmedqa/data/ori_pqal.json', 'r') as file:
    data = json.load(file)

# Convert the dictionary to a list of items and shuffle
items = list(data.items())
random.shuffle(items)

# Split the data
train_split = int(0.7 * len(items))  # 70% for training
validate_split = int(0.85 * len(items))  # Additional 15% for validation

train_items = items[:train_split]
validate_items = items[train_split:validate_split]
test_items = items[validate_split:]

# Convert the lists back to dictionaries
train_data = dict(train_items)
validate_data = dict(validate_items)
test_data = dict(test_items)

print(len(train_data))
print(len(validate_data))
print(len(test_data))

# Save the splits to new JSON files
with open('data/pubmedqa_train.json', 'w') as file:
    json.dump(train_data, file, indent=4)

with open('data/pubmedqa_validate.json', 'w') as file:
    json.dump(validate_data, file, indent=4)

with open('data/pubmedqa_test.json', 'w') as file:
    json.dump(test_data, file, indent=4)

```
### Using the 43B model to generate the test dataset using zero shot prompts
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/04453b9f-b870-467d-b65c-5e0d45008282)

### Zero shot on the full dataset
```
for name, llm in tqdm(llms.items()):
    underline = "-"*len(name)
    print(f'{name.upper()}\n{underline}\n')
    
    llm.evaluate(prompts_and_answers,
                get_clean_prediction=strip_response,
                write_results_to_csv=True,
                experiment_name='Zero Shot',
                csv_file_name='experiment_results/pubmed_experiment_results.csv',
                tokens_to_generate=1)
    print()
```
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/3f15e4a7-4eb2-4bca-9829-91308e1a5142)

![image](https://github.com/ObrienlabsDev/blog/assets/24765473/4aa84cae-f45a-48d4-9217-a113ab63b97e)

![image](https://github.com/ObrienlabsDev/blog/assets/24765473/871a4c37-de53-41fc-bb1f-57e000f59479)

### Few Shot PRompting
- remove 3 from the training dataset (use them only for testing the model)
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/fa425a6a-c7d4-44d1-84ba-b9647f3818b8)

#### Instruction Tuned models - IT where "IT Uses input/output pairs and specific instructions on how to perform the task."

first non-IT models
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/11c0e996-8465-4ee2-b2cb-0406bb129736)

Full model run
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/188a5ef5-10fc-4bd3-918c-32f8ec4670b1)


## 24: Gradient Based search
### P-Tuning
MLP (Multi Layer Perceptron) neural network is trained as a Prompt Encoder (typically a several million parameter LLM in itself) to emit Virtual Tokens (Virtual Prompts, Soft Prompts or Virtual Embeddings) which are added to the models import improving responses.  The weights of the LLM model are frozen and only the PE weights are adjusted - which makes this an "efficient" tuning mechanism.   In reality it is not the LLM that is trained - only the Prompt Encoder

In the LLM Pipeline - the MLP sits just after the embeddings step after the prompt is tokenized - with virtual tokens being submitted to the LLM instead of the original tokens from the prompt.  We virtualize the prompt via an intermediate MLP step.

P tuning can have the same performance with a small subset of data - that a full supervised training session would have.

To quote NVidia DLI
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/b118334a-fda2-470f-8a34-b0b923c20391)


## 27 - Evaluate P-Tuning on full dataset
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/3d46d6be-abed-4471-aa9e-8ed3734c8deb)

## 28 - LoRA (Low Rank Adaptation) PEFT
Essentially LoRA overlays the existing LLM matrix by multiplying by a TBD r size matrix (or single dimensional vector) - to put effectively adapters in the LLM and leaving most of the original LLM matrix untouched.

#### Performance Improvement using LoRA can be within 20% of the 20B model and even 43B model in terms of the origin 7B model

As we know the smaller model runs faster and in a smaller GPU VRAM footprint and could be the difference between running a 2B Gemma on one GPU and the 7B Gemma on two GPU's with the performance limiting NVlink or PCIe sharing bandwidth.
Zero shot prompting with LoRA model
```
model.evaluate(prompts_and_answers,
            get_clean_prediction=strip_response,
            write_results_to_csv=True,
            experiment_name='LoRA',
            csv_file_name='experiment_results/pubmed_experiment_results.csv',
            model_description='gpt-8b-000',
            tokens_to_generate=1)
```
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/54040dc1-e7d1-4b33-aeaa-39a2af277b95)





