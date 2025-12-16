

==**Retrieval part**==

- include facts in the prompt to help the LLM avoid hallucinations
- leverage data that the LLM might not have been trained on.

**High Level Components of RAG system**

- [ ] A Collection of Documents (Corpus)
- [ ] Input from user
- [ ] A similarity measure between the collection of documents and the user input

**Steps for a querying RAG system**

- [ ] Receieve user input
- [ ] Perform similarity measure
- [ ] Post-process the user input and the fetched documents

**Post processing ---> done with LLM's**

**![[Pasted image 20240910140537.png]]**


Now for creating Retrieval part of Retrieval Augmented system :-
 Create a python file :- retrieval_part.py
```

corpus_of_documents = [
    "Take a leisurely walk in the park and enjoy the fresh air.",
    "Visit a local museum and discover something new.",
    "Attend a live music concert and feel the rhythm.",
    - "Go for a hike and admire the natural scenery.",
    "Have a picnic with friends and share some laughs.",
    "Explore a new cuisine by dining at an ethnic restaurant.",
    "Take a yoga class and stretch your body and mind.",
    "Join a local sports league and enjoy some friendly competition.",
    "Attend a workshop or lecture on a topic you're interested in.",
    "Visit an amusement park and ride the roller coasters."
]

#jaccard similarity algorithm used
def jaccard_similarity(query, document):
    query = query.lower().split(" ")
    document = document.lower().split(" ")
    intersection = set(query).intersection(set(document))
    union = set(query).union(set(document))
    return len(intersection)/len(union)

def return_response(query, corpus):
    similarities = []
    for doc in corpus:
        similarity = jaccard_similarity(user_input, doc)
        similarities.append(similarity)
    return corpus_of_documents[similarities.index(max(similarities))]


user_prompt = "What is a leisure activity that you like?"
user_input = "I like to hike"

print(return_response(user_input, corpus_of_documents))

```


after running this python script you can tweaks the ``user_input`` part for what you want.

**Till this part no ==Post processing== part is done here**

there will be some error in the statement like :-

if you put the user input as `I do not like to hike` then also it will give output :-

`Go for a hike and admire the natural scenery.`

**==This error will be corrected in the augmented generation part==**

==Augmented Generation :-==

change the `user_input` in the previous code to anything like `user_input = "NULL"`

**Now :-**

Install Ollama and pull any `chat or text` model like llama2 , llama3.1, llava .....etc

run

`ollama serve`

Ollama API is hosted on localhost at port 11434 always
check by running in browser

`localhost:11434`

it'll show this :-

![[Pasted image 20240910233047.png]]

making use of llm's API hosted on local host    `http://localhost:11434/api/generate`

Example of making use of ollama's local API using curl :-

```
curl http://localhost:11434/api/generate -d '{
"model": "llama3.1",  
"prompt": "what is the water made of?",
"stream": false }'

```

*Run it and see the output*

**Now implementing it in our RAG :-** 

In the same file further continue

Caution:- remove the `print` function written before `return_response` variable.

```
import requests
import json

user_input = input()
relevant_document = return_response(user_input, corpus_of_documents)
full_response = []
# https://github.com/jmorganca/ollama/blob/main/docs/api.md
prompt = """
You are a bot that makes recommendations for activities. You answer in very short sentences and do not include extra information.
This is the recommended activity: {relevant_document}
The user input is: {user_input}
Compile a recommendation to the user based on the recommended activity and the user input.
"""

url = 'http://localhost:11434/api/generate'
data = {
    "model": "llama2-uncensored",
    "prompt": prompt.format(user_input=user_input, relevant_document=relevant_document)
}
headers = {'Content-Type': 'application/json'}
response = requests.post(url, data=json.dumps(data), headers=headers, stream=True)
try:
    count = 0
    for line in response.iter_lines():
        # filter out keep-alive new lines
        # count += 1
        # if count % 5== 0:
        #     print(decoded_line['response']) # print every fifth token
        if line:
            decoded_line = json.loads(line.decode('utf-8'))
            
            full_response.append(decoded_line['response'])
finally:
    response.close()
print(''.join(full_response))
```

after completing this run the python script and give the input.

Here are some of the Outputs:-

![[Pasted image 20240911002550.png]]

![[Pasted image 20240911002616.png]]

Now you have build a custom RAG from scratch.

Here is how it works :-


![[Pasted image 20240911150547.png]]


