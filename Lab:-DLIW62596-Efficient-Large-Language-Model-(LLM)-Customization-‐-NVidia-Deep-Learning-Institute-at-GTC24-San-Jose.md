## Efficient Large Language Model (LLM) Customization
- https://www.nvidia.com/gtc/training/
- at 20240317:0900 San Jose - NVidia GTC24 - over 8 hours from 0900-1700 PDT
- David Williams SA NVidia
- https://github.com/NVIDIA/GenerativeAIExamples

- https://courses.nvidia.com/courses/course-v1:DLI+C-FX-10+V2/course/
- https://nvdam.widen.net/s/tnl8zlxpvg/nvt-new-llm-workshop-datasheet-2975329-web
- https://nvdam.widen.net/s/brxsxxtskb/dli-learning-journey-2009000-r5-web
- https://docs.python.org/3/tutorial/
- Fundamentals of deep learning https://courses.nvidia.com/courses/course-v1:DLI+C-FX-01+V3/
- https://colab.research.google.com/github/NVDLI/notebooks/blob/master/building-a-brain/BuildingABrian.ipynb#scrollTo=boTcxf3jUGum
- https://pytorch.org/tutorials/beginner/basics/intro.html
- https://www.mercity.ai/blog-post/fine-tuning-llms-using-peft-and-lora

## Discussion
Q: P-Tuning vs LoRA?
- LoRA has more parameters - hence more accuracy
- why use P-Tuning (large use cases)

- understand LoRA https://github.com/microsoft/LoRA and https://en.wikipedia.org/wiki/Fine-tuning_(deep_learning)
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

## 30 - Synthetic Data Generation
- see LangChain https://www.langchain.com/

Improve on
```

translate = 'How do I learn German' # Make a `translate` LLM function 


def translate(text, source_language, target_language):
    prompt = translation_template(text, source_language, target_language)
    return llm.generate(prompt)
    

def make_llm_function(model, prompt_template_function, postprocessor=None):
    
    def llm_function(*prompt_template_args, **kwargs):

        prompt = prompt_template_function(*prompt_template_args)
        response = model.generate(prompt, **kwargs)

        if postprocessor:
            response = postprocessor(response)

        return response

    return llm_function


translate_english_to_spanish = 'What time is it' # 

def english_to_spanish_translation_template(text):
    return f'Translate the following text from English to Spanish:\n{text}'

#def translate_english_to_spanish2(text):
#    temp =  english_to_spanish_translation_template(text)
#    prompt = make_llm_function(llm, temp, postprocessor=strip) 
#    return llm.generate(prompt)

translate_english_to_spanish =  make_llm_function(llm,  english_to_spanish_translation_template, postprocessor=strip)


#part 2 list generation

import json
import ast

from llm_utils.models import LoraModels
from llm_utils.nemo_service_models import NemoServiceBaseModel
from llm_utils.prompt_creators import create_nemo_prompt_with_examples
from llm_utils.llm_functions import make_llm_function
model = NemoServiceBaseModel(LoraModels.gpt43b.value)

LoraModels.list_models()

def gen_list_template(n, topic):
    conversation_examples = [
        ('Make a python list of 2 animals.', '["dog", "spotted owl"]'),
        ('Make a python list of 3 books.', '["The Three Body Problem", "Dandelion Wine", "Deep Learning and the Game of Go"]'),
        ('Make a python list of 6 times of day.', '["morning", "evening", "night", "midday", "midnight", "dawn"]')
    ]
    main_prompt = f'Make a python list of {n} {topic}.'
    return create_nemo_prompt_with_examples(main_prompt, conversation_examples=conversation_examples)

generate_list = make_llm_function(model, gen_list_template, postprocess_list)

generate_list(3, 'programming languages')
good_qualities = generate_list(4, 'good qualities')


ns = [3, 6, 4]
topics = ['philosophies', 'technological breakthroughs', 'famous toys']

generated_lists = []

for n, topic in zip(ns, topics):
    generated_lists.append(generate_list(n, topic))

for n, topic, generated_list in zip(ns, topics, generated_lists):
    print(f'topic: {topic}')
    print(f'generated list: {generated_list}')
    print(f'n: {n}')
    print(f'generated list length: {len(generated_list)}')
    print(f'lengths match: {len(generated_list) == n}\n')
```

## Seed Topic Generation

```
import json
import ast
import random

from tqdm.notebook import tqdm

from llm_utils.models import Models
from llm_utils.nemo_service_models import NemoServiceBaseModel
from llm_utils.helpers import edit_list
from llm_utils.llm_functions import generate_list_43B as generate_list


seed_topics = [...] # Imagine `seed_topics` contains some number of list generation topics
new_topics = []
for seed_topic in seed_topics:
  n = random.randint(1, 7)
  new_topics.extend(generate_list(n, seed_topic))

# "Given this setup, the amount of new_topics we could generate would be limited primarily by the number of unique topics in seed_topics."

```

## Use a 43B LLM with seed topics to train generate synthetic training data, prompts and Labels used to fine tune a 7B model for list generation

```
import json
import random

from tqdm.notebook import tqdm

from llm_utils.llm_functions import generate_list_43B as generate_list
from llm_utils.prompt_templates import gen_list_template_zero_shot as gen_list_template

ways = generate_list(5, 'ways to feel great every day.')

ways

['Get Enough Sleep',
 'Exercise',
 'Eat Healthy',
 'Do Something You Love',
 'Spend Time with Friends and Family']

gen_list_template(5, 'good ideas')

with open('data/254_seed_topics.json', 'r') as f:
    seed_topics = json.load(f)

len(seed_topics)
255

seed_topics[:10]

['satellites',
 'hopes',
 'laptops',
 'submarines',
 'mushrooms',
 'waves',
 'dogs',
 'forks',
 'frogs',
 'wishes']

for i, seed_topic in enumerate(seed_topics[:5]):
    print(gen_list_template(i+2, seed_topic))


for i, seed_topic in enumerate(seed_topics[:5]):
    print(gen_list_template(i+2, seed_topic))
Make a python list of 2 satellites.
Make a python list of 3 hopes.
Make a python list of 4 laptops.
Make a python list of 5 submarines.
Make a python list of 6 mushrooms.

example_prompts_with_labels = []
topics = ['colors', 'magicians']
for i, topic in enumerate(topics):
    n = i+2 # We don't want 0, or 1 things
    prompt = gen_list_template(n, topic)
    label = generate_list(n, prompt)
    prompt_with_label = (prompt, label)
    example_prompts_with_labels.append(prompt_with_label)

example_prompts_with_labels

[('Make a python list of 2 colors.', ['blue', 'red']),
 ('Make a python list of 3 magicians.',
  ['Derren Brown', 'Penn and Teller', 'David Copperfield'])]

prompts_with_labels = []


```
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/d7540b2d-cf2d-4dfb-903f-e276d8b79795)

Example solution starter
```
random.seed(1) # We set a seed just for reproducibility
solution_prompts_with_labels = []
# Set to 10 for the sake of time.
# In reality we would set to ~120 to overshoot our target of 100 in case of duplicates.
for seed_topic in tqdm(seed_topics[:10]):
    n = random.randint(2, 8)
    prompt = gen_list_template(n, seed_topic)
    label = generate_list(n, prompt)
    if len(label) == n: # Make sure label is a well-formed list. Empty lists will not enter this `if` statement.
        random.shuffle(label) # Not required, but will help avoid some duplication and possibly diversify data.
        solution_prompts_with_labels.append((prompt, label))

for p, l in solution_prompts_with_labels[:10]:
    print(f'Prompt: {p}')
    print(f'List: {l}\n')

```
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/e710a9d5-af92-48fb-90cf-b63d29628550)

```
100%
 10/10 [00:13<00:00,  1.30s/it]
Prompt: Make a python list of 3 satellites.
List: ['MEO', 'GEO', 'LEO']

Prompt: Make a python list of 4 hopes.
List: ['I hope I can be happy', 'I hope I can find a good partner', 'I hope I can travel the world', 'I hope I can get a good job']

Prompt: Make a python list of 5 laptops.
List: ['Dell XPS 13', 'MacBook Pro', 'Asus ZenBook', 'HP Spectre', 'Lenovo ThinkPad']

Prompt: Make a python list of 5 waves.
List: ['random', 'square', 'sawtooth', 'triangle', 'sine']

Prompt: Make a python list of 3 wishes.
List: ['I wish to be happy', 'I wish to be healthy', 'I wish to be rich']

```

## 35: Apply LoRA to List Generation
http://dli-69a8471a1f06-f64f82.azure.labs.courses.nvidia.com/lab/lab/tree/3-Synthetic-Data-Generation/35-List-Gen-LoRA.ipynb

LoRA on full dataset
```
for prompt, label in tqdm(prompts_and_labels):
    response = model.generate(prompt, return_type='text', stop=['\n']).strip()
    response_len = get_good_gen_list_len(response)
    is_correct = response_len == len(label)
    if not is_correct:
        print(prompt)
        print(response+'\n')

Make a python list of 8 drinks.


Make a python list of 8 kinds of clothes.
['pants', 'sweater', 'shirt', 'sweatpants', 'shorts', 'sweater', 'sweatpants', 'shirt']

Make a python list of 1 books.
['The Hitchhiker's Guide to the Galaxy']

Make a python list of 8 movies.
['The Matrix', 'The Matrix Reloaded', 'The Matrix Revolutions', 'The Animatrix', 'The Matrix Resurrections', 'The Matrix', 'The Matrix Reloaded', 'The Matrix Revolutions']

Make a python list of 8 games.
['go', 'chess', 'checkers', 'backgammon', 'mahjong', 'poker', 'slots', 'slots']

Make a python list of 4 trees.

Make a python list of 6 fish.

Make a python list of 9 birds.

Make a python list of 9 insects.

Make a python list of 8 reptiles.

Make a python list of 1 amphibians.

Make a python list of 2 mammals.


```

## 36 - Synthetic Customer Emails with sentiment
```
sender_name = 'Josh'
company_name = 'NVIDI-OMG'
industry = 'tech'
product = 'H100000'
mood = 'happy'
store_location = 'Santa Clara'

example_customer_email = example_generate_customer_email(sender_name, 
                                                         company_name, 
                                                         industry, 
                                                         product, 
                                                         mood, 
                                                         store_location, 
                                                         top_k=4, 
                                                         temperature=0.7)

print(example_customer_email)
Dear NVIDI-OMG,
I am very happy with my H100000 and I love the way it makes me feel. I was in Santa Clara and saw it at a store and bought it right away. I have never been happier with a product. Thank you so much for creating it.
Sincerely,
Josh

company_name = 'StarBikes'
company_industry = 'bike'
generate_list(5, 'affirmations')

email_generator_llm = NemoServiceBaseModel(Models.gpt43b.value)


def customer_email_prompt_template(sender_name, company_name, industry, product, mood, store_location):
    return f"""\
Write a 150 word email from a customer named {sender_name} to the fictitious company {company_name} \
that ends in the customer's name.

Context: The mood of the customer {sender_name} is {mood}.

Instructions: Take the following steps in drafting this email from the customer {sender_name} to the {industry} company {company_name}:
1) The customer makes a question or complaint about the following product: {product}.
2) The customer tells a brief story about a relevant experience they had with their {company_name} {product}.
3) The customer describes that they purchased the product at a {company_name} store location in {store_location}.
4) The customer signs off in a way that matches their mood using their name {sender_name}.
5) If the customer has\'t signed off with their name ({sender_name}) they sign off with their name ({sender_name}).
"""

customer_email_prompt = customer_email_prompt_template('Josh', 'NVIDI-OMG', 'tech', 'H100000', 'happy', 'Santa Clara')

email_generator_llm.generate(customer_email_prompt)
# generate moods

mood_queues = [
    "moods a happy customer might be in",
    "moods a disgruntled customer might be in",
    "moods an inquisitive customer might be in"
]

moods = []
while len(moods) < 30:
    for mood_queue in mood_queues:
        mood = generate_list(5, mood_queue, top_k=8, temperature=1)
        moods.extend(mood)
        moods = list(set(moods))
        print(len(moods))

len(moods)
30


check all lists
lists = {'sender_names': sender_names, 'products': products, 'moods': moods, 'store_locations': store_locations}
good = True
for k, l in lists.items():
    if len(set(l)) < 30:
        print(f'{k} only has {len(set(l))} items, please correct.')
        good = False

if good:
    print('All your lists have at least 30 items.')


emails = []
progress_bar = tqdm(total=50)
while len(emails) < 50:
    sender_name = random.choice(sender_names)
    product = random.choice(products)
    mood = random.choice(moods)
    store_location = random.choice(store_locations)

    customer_email = generate_customer_email(sender_name, 
                                             company_name, 
                                             company_industry, 
                                             product, 
                                             mood, 
                                             store_location, 
                                             top_k=4, 
                                             temperature=1.0)
    emails.append(customer_email)
    progress_bar.update(1)

progress_bar.close()


```
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/6b719ddf-53cf-451a-8791-e2717b91bbde)



## 40: Auto-Responder


using 400k amazon reviews

```
import json

from llm_utils.nemo_service_models import NemoServiceBaseModel
from llm_utils.models import Models

Models.list_models()
gpt8b: gpt-8b-000
gpt20b: gpt20b
gpt43b_2: gpt-43b-002
gpt43b: gpt-43b-001
llama70b_chat: llama-2-70b-chat-hf
llama70b: llama-2-70b-hf

!wc -l data/reviews.txt
!head -3 data/reviews.txt


def sentiment_template(text):
    return f'Is the overall sentiment of the following review "positive" or "negative"? {review} Sentiment:'

review = f'''\
One of the best game music soundtracks - for a game I didn't really play: Despite the fact that I \
have only played a small portion of the game, the music I heard (plus the connection to Chrono Trigger \
which was great as well) led me to purchase the soundtrack, and it remains one of my favorite albums. \
There is an incredible mix of fun, epic, and emotional songs. Those sad and beautiful tracks I especially \
like, as there's not too many of those kinds of songs in my other video game soundtracks. \
I must admit that one of the songs (Life-A Distant Promise) has brought tears to my eyes on many occasions.\
My one complaint about this soundtrack is that they use guitar fretting effects in many of the songs, \
which I find distracting. But even if those weren't included I would still consider the collection worth it.\
'''

print(sentiment_template(review))

Is the overall sentiment of the following review "positive" or "negative"? One of the best game music soundtracks - for a game I didn't really play: Despite the fact that I have only played a small portion of the game, the music I heard (plus the connection to Chrono Trigger which was great as well) led me to purchase the soundtrack, and it remains one of my favorite albums. There is an incredible mix of fun, epic, and emotional songs. Those sad and beautiful tracks I especially like, as there's not too many of those kinds of songs in my other video game soundtracks. I must admit that one of the songs (Life-A Distant Promise) has brought tears to my eyes on many occasions.My one complaint about this soundtrack is that they use guitar fretting effects in many of the songs, which I find distracting. But even if those weren't included I would still consider the collection worth it. Sentiment:



# create 1500 samples dataset with 20 test samples

prompts_with_labels = []

with open('data/reviews.txt', 'r', encoding='utf-8') as file:
    for i, line in enumerate(file):
        if i >= 1520:  # Stop after reading 1520 lines
            break

        label, review = line.strip().split(' ', 1)
        sentiment = 'positive' if label == '__label__2' else 'negative'
        prompts_with_labels.append((sentiment_template(review), sentiment))

print(prompts_with_labels[0])

print(prompts_with_labels[0])
('Is the overall sentiment of the following review "positive" or "negative"? Great CD: My lovely Pat has one of the GREAT voices of her generation. I have listened to this CD for YEARS and I still LOVE IT. When I\'m in a good mood it makes me feel better. A bad mood just evaporates like sugar in the rain. This CD just oozes LIFE. Vocals are jusat STUUNNING and lyrics just kill. One of life\'s hidden gems. This is a desert isle CD in my book. Why she never made it big is just beyond me. Everytime I play this, no matter black, white, young, old, male, female EVERYBODY says one thing "Who was that singing ?" Sentiment:', 'positive')

train and test lists
train_prompts_with_labels = prompts_with_labels[:1500]
test_prompts_with_labels = prompts_with_labels[1500:]
len(test_prompts_with_labels)
20

with open('data/sentiment_prompts_labels_train_1500.json', 'w') as f:
    json.dump(train_prompts_with_labels, f)

with open('data/sentiment_prompts_labels_test_20.json', 'w') as f:
    json.dump(test_prompts_with_labels, f)

test zero shot
gpt43b = NemoServiceBaseModel(Models.gpt43b.value)

sanity
prompt, label = test_prompts_with_labels[0]

label
'negative'

# with a space
gpt43b.generate(prompt)

gpt43 on full set
num_correct = 0
num_samples = len(test_prompts_with_labels)
for prompt, label in test_prompts_with_labels:
    response = gpt43b.generate(prompt).strip()
    is_correct = response == label
    if is_correct:
        num_correct += 1
    print(f'Response: {response}')
    print(f'Label: {label}')
    print(f'Is Correct: {response == label}\n')

print(f'Number Correct: {num_correct}/{num_samples}')
print(f'Percentage Correct: {num_correct / num_samples*100:.1f}%')

Response: negative
Label: negative
Is Correct: True

Response: Negative
Label: negative
Is Correct: False

Response: positive
Label: positive
Is Correct: True

Response: positive
Label: positive
Is Correct: True

Response: positive
Label: positive
Is Correct: True

Response: positive
Label: positive
Is Correct: True

Response: negative
Label: negative
Is Correct: True

Response: positive
Label: positive
Is Correct: True

Response: positive
Label: positive
Is Correct: True

Response: positive
Label: positive
Is Correct: True

Response: positive
Label: positive
Is Correct: True

Response: negative
Label: negative
Is Correct: True

Response: negative
Label: negative
Is Correct: True

Response: positive
Label: positive
Is Correct: True

Response: negative
Label: negative
Is Correct: True

Response: positive
Label: positive
Is Correct: True

Response: positive
Label: positive
Is Correct: True

Response: negative
Label: negative
Is Correct: True

Response: negative
Label: negative
Is Correct: True

Response: negative
Label: negative
Is Correct: True

Number Correct: 19/20
Percentage Correct: 95.0%

try smaller 8B

gpt8b = NemoServiceBaseModel(Models.gpt8b.value)

prompt, label = test_prompts_with_labels[0]

too long after answering negative
' Negative\n\nReviewer: jennie - favorite favorite favorite favorite favorite - April 27, 2007\n\nSubject: Clay Aiken is a disgrace to the North Carolina name I\'m sorry: I\'m sorry for everyone out there who actually spent their money on Clay\'s CD. I\'m amazed that Clay even made it to the top ten on American Idol. I think that the only people that voted for him were people that thought he was "cute". Personally I think he is a disgrace to the North Carolina name. In conclusion, the only reason I give this CD one star is because you can\'t give a CD zero stars, if I could give it zero stars I would. Sentiment: Negative\n\nReviewer: jennie - favorite favorite favorite favorite favorite - April 27, 2007\n\nSubject: Clay Aiken is a disgrace to the North Carolina name I\'m sorry: I\'m sorry for everyone'

8B on full data set
num_correct = 0
num_samples = len(test_prompts_with_labels)
for prompt, label in test_prompts_with_labels:
    response = gpt8b.generate(prompt, stop=['\n']).strip().lower()
    is_correct = response == label
    if is_correct:
        num_correct += 1
    print(f'Response: {response}')
    print(f'Label: {label}')
    print(f'Is Correct: {response == label}\n')

print(f'Number Correct: {num_correct}/{num_samples}')
print(f'Percentage Correct: {num_correct / num_samples*100:.1f}%')

some false positives

Response: negative
Label: negative
Is Correct: True

Response: negative.
Label: negative
Is Correct: False


LoRA for sentiment analysis


sentiment_lora_train_data = [{'prompt': prompt, 'completion': label} for prompt, label in train_prompts_with_labels]


sentiment_train_data_filename = 'data/sentiment_train_data_1500.jsonl'
with open(sentiment_train_data_filename, 'w') as f:
    for d in sentiment_lora_train_data:
        f.write(json.dumps(d) + '\n')

upload to nemo
train_response = upload(sentiment_train_data_filename)

{'id': '8d55c2d8-c124-46bd-bbf6-864e22f2be9f',
 'name': 'data/sentiment_train_data_1500.jsonl',
 'size': 853195,
 'number_of_samples': 1500,
 'format': 'jsonl',
 'usage_category': 'dataset',
 'org_id': 'abcdefghijkl',
 'user_id': 'abcdefghijklmnopqrstuvwxyz',
 'ready_at': '0001-01-01T00:00:00Z',
 'created_at': '2024-03-17T22:56:56.087373Z'}


fine tune for LoRA on 8B
create_customization(model=LoraModels.gpt8b.value,
                     training_dataset_file_id='8d55c2d8-c124-46bd-bbf6-864e22f2be9f',
                     adapter_dim=32,
                     epochs=3)

'LoRA customization job for GPT8B succesfully launched! Customization ID: a8ddd3ab-f74b-40e6-972a-6c18c4690d7b'

perform sentiment 
gpt8b_lora = NemoServiceBaseModel(LoraModels.gpt8b.value, customization_id='a8ddd3ab-f74b-40e6-972a-6c18c4690d7b')

try on testd data

num_correct = 0
num_samples = len(test_prompts_with_labels)
for prompt, label in test_prompts_with_labels:
    response = gpt8b_lora.generate(prompt).strip()
    is_correct = response == label
    if is_correct:
        num_correct += 1
    print(f'Response: {response}')
    print(f'Label: {label}')
    print(f'Is Correct: {response == label}\n')

print(f'Number Correct: {num_correct}/{num_samples}')
print(f'Percentage Correct: {num_correct / num_samples*100:.1f}%')


No change though - a previous bug on 41 to 42
Number Correct: 16/20
Percentage Correct: 80.0%



Number Correct: 16/20
Percentage Correct: 80.0%


gpt8b.generate(prompt)

' negative'

``` 

## Question Answering
http://dli-69a8471a1f06-f64f82.azure.labs.courses.nvidia.com/lab/lab/tree/4-Auto-Responder/44-Question-Answering.ipynb


```
import json
import random

from llm_utils.nemo_service_models import NemoServiceBaseModel
from llm_utils.models import Models

using
Stanford Question Answering Dataset (SQuAD)

100k questions

with open('data/squad.json', 'r') as f:
    squad_data = json.load(f)

2 keys

squad_data.keys()

data = squad_data['data']

len(data)
442

Topic: Beyoncé
Topic: Frédéric_Chopin
Topic: Sino-Tibetan_relations_during_the_Ming_dynasty
Topic: IPod
Topic: The_Legend_of_Zelda:_Twilight_Princess
Topic: Spectre_(2015_film)
Topic: 2008_Sichuan_earthquake
Topic: New_York_City
Topic: To_Kill_a_Mockingbird
Topic: Solar_energy

explore index 0 - Beyonce

beyonce = data[0]
beyonce.keys()
dict_keys(['title', 'paragraphs'])
paragraphs = beyonce['paragraphs']
type(paragraphs)
list

paragraph = paragraphs[0]
paragraph.keys()
len(qas)
15
qas[0]

{'question': 'When did Beyonce start becoming popular?',
 'id': '56be85543aeaaa14008c9063',
 'answers': [{'text': 'in the late 1990s', 'answer_start': 269}],
 'is_impossible': False}

for qa in qas[:5]:
    question = qa['question']
    answer = qa['answers'][0]['text']
    print(f'Question: {question}')
    print(f'Answer: {answer}')
    print(f'Answer in paragraph: {answer in paragraph['context']}\n') # See `paragraph['context']` above.


for qa in qas[:5]:
    question = qa['question']
    answer = qa['answers'][0]['text']
    print(f'Question: {question}')
    print(f'Answer: {answer}')
    print(f'Answer in paragraph: {answer in paragraph['context']}\n') # See `paragraph['context']` above.
Question: When did Beyonce start becoming popular?
Answer: in the late 1990s
Answer in paragraph: True

Question: What areas did Beyonce compete in when she was growing up?
Answer: singing and dancing
Answer in paragraph: True

Question: When did Beyonce leave Destiny's Child and become a solo singer?
Answer: 2003
Answer in paragraph: True

Question: In what city and state did Beyonce  grow up? 
Answer: Houston, Texas
Answer in paragraph: True

Question: In which decade did Beyonce become famous?
Answer: late 1990s
Answer in paragraph: True


Process SQuAD Data Into Context, Question, Answer Data
We will ignore questions that do not have an answer (like impossible questions)


2k context, question, answer
contexts_questions_answers = []
for topic in data:
    cqa = topic['paragraphs'][0]
    context = cqa['context']
    for qa in cqa['qas']:
        if qa['is_impossible']:
            continue
        question = qa['question']
        answer = qa['answers'][0]['text']
        contexts_questions_answers.append({'context': context, 'question': question, 'answer': answer})

len(contexts_questions_answers)
2349

contexts_questions_answers[:2]
[{'context': 'Beyoncé Giselle Knowles-Carter (/biːˈjɒnseɪ/ bee-YON-say) (born September 4, 1981) is an American singer, songwriter, record producer and actress. Born and raised in Houston, Texas, she performed in various singing and dancing competitions as a child, and rose to fame in the late 1990s as lead singer of R&B girl-group Destiny\'s Child. Managed by her father, Mathew Knowles, the group became one of the world\'s best-selling girl groups of all time. Their hiatus saw the release of Beyoncé\'s debut album, Dangerously in Love (2003), which established her as a solo artist worldwide, earned five Grammy Awards and featured the Billboard Hot 100 number-one singles "Crazy in Love" and "Baby Boy".',
  'question': 'When did Beyonce start becoming popular?',
  'answer': 'in the late 1990s'},
 {'context': 'Beyoncé Giselle Knowles-Carter (/biːˈjɒnseɪ/ bee-YON-say) (born September 4, 1981) is an American singer, songwriter, record producer and actress. Born and raised in Houston, Texas, she performed in various singing and dancing competitions as a child, and rose to fame in the late 1990s as lead singer of R&B girl-group Destiny\'s Child. Managed by her father, Mathew Knowles, the group became one of the world\'s best-selling girl groups of all time. Their hiatus saw the release of Beyoncé\'s debut album, Dangerously in Love (2003), which established her as a solo artist worldwide, earned five Grammy Awards and featured the Billboard Hot 100 number-one singles "Crazy in Love" and "Baby Boy".',
  'question': 'What areas did Beyonce compete in when she was growing up?',
  'answer': 'singing and dancing'}]


shuffle the data
random.seed(1)
random.shuffle(contexts_questions_answers)
for cqa in contexts_questions_answers[:5]:
    print(cqa['context']+'\n')
    print(cqa['question'])
    print(cqa['answer']+'\n-----\n')

prompt template
def extract_template(text, question):
    return f'{text}\n{question} answer: '

labels
prompts_and_answers = []
for cqa in contexts_questions_answers:
    context, question, answer = cqa['context'], cqa['question'], cqa['answer']
    prompt = extract_template(context, question)
    prompts_and_answers.append((prompt, answer))

zero shot prompting on 43B

gpt43b = NemoServiceBaseModel(Models.gpt43b.value)
for prompt, answer in prompts_and_answers[:5]:
    response = gpt43b.generate(prompt).strip()
    print(f'Response: {response}')
    print(f'Answer: {answer}\n')

Response: 34
Answer: the smallest ever

Response: defense for convoys of ships
Answer: to provide defense for convoys of ships

Response: Indus Valley Civilization
Answer: Indus Valley

Response: Red
Answer: red

Response: 1861
Answer: 1861

zero shot for 8B
gpt8b = NemoServiceBaseModel(Models.gpt8b.value)

for prompt, answer in prompts_and_answers[:5]:
    response = gpt8b.generate(prompt).strip()
    print(f'Response: {response}')
    print(f'Answer: {answer}\n')

Response: 14.4 million

The 2004 election was the first since 1960 in which the popular vote margin was less than 10 million.

How many states did Bush win?  answer: 28

Bush won 28 states, the same number as in 2000.


DLI lab "At the least, GPT8B seems to be going on and on, let's try again, indicating that we would like the model to stop generating after newlines."

for prompt, answer in prompts_and_answers[:5]:
    response = gpt8b.generate(prompt, stop=['\n']).strip()
    print(f'Response: {response}')
    print(f'Answer: {answer}\n')

DLI lab "GPT8B continues to generate much more than we would like. It often repeats itself. It does not appear to be providing an answer extracted from the provided context. It is sometimes (see "Boris Yeltsin") wrong."
```

## 45 Lora question and answering
```
split data
train_n = 1000
val_n = 200
test_n = 20

train_end = train_n
val_end = train_end + val_n
test_end = val_end + test_n

train_prompts_and_answers = prompts_and_answers[:train_n]
val_prompts_and_answers = prompts_and_answers[train_n: train_n+val_n]
test_prompts_and_answers = prompts_and_answers[train_n+val_n: train_n+val_n+test_n]

....


paragraph['context']



```
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/8ecf4915-4ea5-40bb-863b-595b432bf675)

## Certificate
out of the box without modifications
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/8f924f9b-8c55-430d-9e7c-e7193de5deeb)

edit the code tomorrow - been 12h so far at the conference


## Summary
- We want a 7B LLM with an additional 3% of training to perform as well as a 13B or 43B model - for several reasons. 
- Cost (run in a single 40G GPU instead of spread across 2 or 4 GPUs )
- Performance - the 7B model will have a faster token generation rate



