## Data Management Plan (Iteration 1)

click on this [Data.json](https://github.com/TrinadhM-dev/GDPProject-02/blob/main/data.json) to view data file.

1. **Summary of Data :** <br><br>
    The "Intents" data is a structured collection of information that is vital for the operation of chatbot. It contains the following fields: <br><br>
    * ****Tag (Intent Tag):**** The "tag" field is a unique identifier associated with each intent. This identifier is used to categorize and distinguish different types of user queries or requests. It helps the chatbot understand the user's intention and determine an appropriate response.<br>
    * ****Patterns (User Input Patterns):**** The "patterns" field includes a list of various user input patterns or questions that users might type or say when interacting with the chatbot. These patterns represent the diverse ways in which users can express a particular intent or request. For instance, if the intent is "greeting," the patterns could include variations like "hello," "hi there," "howdy," and more.,br>
    * ****Responses (Chatbot Responses):**** The "responses" field contains a set of predefined responses that the chatbot should provide when it recognizes a specific intent in the user's input. These responses are crafted to simulate a natural conversation between the user and the chatbot. For example, if the user's input matches the "greeting" intent, the chatbot might respond with "Hello! How can I help you?" or any other relevant greeting.<br><br>
    In essence, the "Intents" data helps the chatbot to understand what users are saying (patterns) and how it should respond (responses) based on the user's intention (tag). This structured data is a crucial part of your chatbot's natural language understanding and conversation management. It serves as a reference guide that enables the chatbot to engage in meaningful dialogues with users.<br><br>
2. ****Initial Plans to Secure Data :****<br><br>
    * ****Regular Backup:**** Implemented regular backups of this data to prevent data loss.
    * ****Access Control:**** Access to this data is restricted to our teammates(authorized users).<br><br>
3. ****Mapping of Functional Requirements to Data Storage:****<br>
     1. ****User Training:****<br>
         Data: The intents data helps in user training by defining how the chatbot should respond to specific user input patterns.
     2. ****Performance (Response Time):****<br>
         Data: Efficient data retrieval from intents to ensure a quick response to user queries.
     3. ****User Feedback:****<br>
         Data: While not directly related, user feedback on chatbot performance and responses can lead to improvements in the intents data.<br>
         Data:We created a seperate [feedback.txt](https://github.com/TrinadhM-dev/GDPProject-02/blob/main/feedback.txt) file to save feedback from users.<br>
     4. ****NLU Capabilities:****<br>
         Data: The intents and responses help the chatbot understand and generate natural language responses.
     5. ****Continuous Improvement:****<br>
         Data: User feedback can contribute to refining the intents and responses, aiding in the chatbot's continuous improvement.


## Data Management Plan (Iteration 2)
1. <b>Data Summary: </b>
The "Intents" dataset has been expanded to accommodate more dynamic interactions and to enhance the chatbot's capacity for personalized user experiences. It now includes the following fields:<br>
•	Entities (User-specific Data): This recognizes and stores specific pieces of data from user inputs, such as names, dates, or product names, to provide tailored responses.<br>
•	Fallback Patterns: An added set of patterns when the bot doesn't recognize the user's input, ensuring that the user is always directed towards a helpful outcome.<br>
2. <b>Mapping of Extended Functional Requirements to Data Storage:</b><br>
•	Handling Unknown Queries: Fallback responses are utilized when the chatbot encounters unrecognized inputs, ensuring users aren't left without guidance.<br>
•	Adaptive Learning: Feedback from users can be used to regularly update and refine the intents, patterns, and responses, allowing the chatbot to learn and adapt over time.<br>
3. <b> Data Handling and Privacy Enhancements:</b><br>
•   User Consent Management: Before storing any user-specific data, the chatbot ensures that explicit consent is obtained from the user. It also provides options to withdraw consent and request data deletion.
