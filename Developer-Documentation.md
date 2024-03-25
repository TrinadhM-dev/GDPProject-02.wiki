## Tools/Services
Below mentioned are the tools and services used to develop the Generative AI chatbot project: <br>
* python      <br>
* Google colab  <br>
* Large Language Model(LLM's)       <br>
* Hugging face     <br>
* Langchain        <br>
* Streamlit      <br>
* sqlite       <br>


## Directions to set up a development environment
Below mentioned are the steps to setup a development environment:
1. Create .ipynb file in Google Colab.
2. Install the necessary libraries.  <br>
**Code:**  
import textwrap   <br>
import os         <br>
from langchain.document_loaders import TextLoader        <br>
os.environ["HUGGINGFACEHUB_API_TOKEN"] = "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"   <br>
3. Load the text document that contains info about the MSACS using langchain textloader. <br>
**Code:**<br>
loader = TextLoader("data.txt",encoding = 'UTF-8')  <br>
document = loader.load() <br>
print(document) <br>
4. Wrap the text to new lines.<br>
**Code:**<br>
def wrap_text_preserve_newlines(text, width=110): <br>
    lines = text.split('\n') <br>
    wrapped_lines = [textwrap.fill(line,width=width) for line in lines] <br>
    wrapped_text = '\n'.join(wrapped_lines) <br>
    return wrapped_text <br>
    print(wrap_text_preserve_newlines(str(document[0]))) <br>

5. Split the text in pre processing. <br>
   from langchain.text_splitter import CharacterTextSplitter  <br>
   text_splitter = CharacterTextSplitter(chunk_size = 1000, chunk_overlap = 0) <br>
   docs = text_splitter.split_documents(document) <br>
   print(docs[0])   <br>
   print(len(docs)) <br>
6. Using HUGGINGFACE embeddings, compress the knowledge from the text document. <br>
  **Code:**  <br>
   #Embedding <br>
   #python -m pip install faiss-cpu <br>
   import faiss <br>
   from langchain.embeddings import HuggingFaceEmbeddings <br>
   from langchain.vectorstores import FAISS <br>
   embeddings = HuggingFaceEmbeddings() <br>
   db = FAISS.from_documents(docs, embeddings) <br>
   query = "Tell me about the course overview?" <br>
   doc = db.similarity_search(query) <br>
   print(wrap_text_preserve_newlines(str(doc[0].page_content))) <br>
7. Next the user prompt is processed using google/flan-T5-xxl LLM. The user prompt will be converted to vector Representation. <br>
  **Code**: <br>
   rom langchain.chains.question_answering import load_qa_chain <br>
   from langchain import HuggingFaceHub <br>
   llm = HuggingFaceHub(repo_id = "google/flan-t5-xxl",model_kwargs={"temperature":0.8, "max_length":512}) <br>
   chain = load_qa_chain(llm, chain_type="stuff") <br>
   queryText = "who are the professors in ACS course?" <br>
   docsResult = db.similarity_search(queryText) <br>
   chain.run(input_documents = docsResult, question = queryText) <br>
8. Using FAISS , the Similarity search is posed on the vector Representation of user prompt and embeddings of text document. <br>
  **Code**: <br>
   queryText = "What is the tuition fee for the Master's in Computer Science program at Northwest Missouri State University?" <br>
   docsResult = db.similarity_search(queryText) <br>
   chain.run(input_documents = docsResult, question = queryText) <br>
9. streamlit is used to provide the user interface for the chatbot.



## Directions to run the code for testing
The <b>gen_ai()</b> is written to continuously send the user prompt to LLM and get the response. This function is imported into user interface code , which run in localhost.

  **Code**: <br>
  def genai_engine(query):<br>
    # Run the chain with the query<br>
    response = chain.run(input_documents=docsResult, question=query)<br>
    return response<br>

  print(genai_engine(query))

## How Developers Modify Code for the Generative AI Chatbot Project

1. <b>Understanding the Objective:</b>To begin modifying the code for our Generative AI chatbot project, developers first grasp the project's objectives and requirements. This involves clarifying what the chatbot should accomplish and the specific functionalities it needs to offer.

2. <b>Analyzing Existing Code:</b>Developers delve into the existing codebase of the Generative AI chatbot, meticulously examining its structure and components. They identify areas that require modification, such as refining the response generation mechanism or enhancing user interaction features.

3. <b>Implementing Modifications:</b> Next, developers implement the necessary changes to the codebase. This could involve integrating new algorithms for response generation, optimizing the chatbot's conversational flow, or adding support for additional languages or platforms.

4. <b>Testing and Validation:</b> Following the implementation of modifications, developers thoroughly test the chatbot to ensure its functionality and performance. This involves running various test scenarios to validate that the changes work as intended and do not introduce any unexpected issues.

5. <b>Iterative Refinement:</b> The modification process is iterative, with developers continuously refining the code based on feedback and testing results. They collaborate with peers and stakeholders to fine-tune the chatbot's behavior and enhance its capabilities over time, ensuring that it delivers a seamless and engaging user experience.
