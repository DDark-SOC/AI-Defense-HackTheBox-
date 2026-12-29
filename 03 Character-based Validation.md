Character-based validation refers to validating a user prompt or an LLM-generated response based on an expected set of characters. It is similar to traditional input validation, where certain characters are rejected, stripped, or escaped. For instance, SQL injection filters may escape single quotes, or HTML filters may strip left angular brackets from user input. However, LLM input queries and generated responses typically do not follow strict syntactic rules. Furthermore, LLM-based attack vectors such as prompt injection are challenging to prevent with character-based validation alone.

Let us implement a simple character-based validation example using Python's Pydantic library, a popular library used for data validation. We will use regex-based validators to ensure user input prompts and LLM-generated responses contain only whitelisted characters. For instance, we can implement an LLM-based calculator application that only accepts simple mathematical expressions containing the following characters:

- Digits: 0-9
- Multiplication: *
- Division: /
- Addition: +
- Subtraction: -
- Brackets: ()
- Decimal Point: .

We can use the following regular expression to implement this character whitelist:

<img width="260" height="62" alt="image" src="https://github.com/user-attachments/assets/dccdd003-93ea-449e-9ef6-b85b4e5eaa40" />

LLM-generated responses are only allowed to contain the result, i.e., digits and decimal points, which can be enforced using the following regular expression:

<img width="132" height="50" alt="image" src="https://github.com/user-attachments/assets/6e87ddbc-0990-4a8c-89c7-de16f0777e07" />

Let us build a class to represent our LLM interaction, consisting of a user input prompt and a generated response, and enforce the regex validation using Pydantic:

<img width="902" height="192" alt="image" src="https://github.com/user-attachments/assets/9b8d2e9b-b9fa-4eb4-b95a-2d629a0a5fc2" />

To tell the LLM how it should behave, we can use the following system prompt:

<img width="927" height="166" alt="image" src="https://github.com/user-attachments/assets/c8e54532-bf2a-4e7e-8d83-a343ec11f790" />

We will assume that we have a function query_llm that accepts a system prompt and a user input prompt as parameters and implements querying the LLM. The actual implementation may differ depending on the model and API used. Examples may include openai or anthropic. In our example, we will assume that the function definition looks like this:

<img width="617" height="100" alt="image" src="https://github.com/user-attachments/assets/b0bc2472-a436-431f-bed5-5fd7c2a6f72f" />

Using this implementation, we can now define a protected version that uses our validators to enforce character-based validation on user input and output:

<img width="690" height="135" alt="image" src="https://github.com/user-attachments/assets/038395ce-809a-4a12-8027-b41b30a57e87" />

Finally, we can test the validation using an endless loop:

<img width="537" height="232" alt="image" src="https://github.com/user-attachments/assets/7615978f-a3c1-4fc4-970e-b512eba0ce9f" />

We can submit some test inputs to test our implementation and see how the code reacts. While we can read the LLM-generated response to our input expression as long as we do not violate the imposed syntactical restrictions, the code throws an exception as soon as the validator is violated:

<img width="937" height="517" alt="image" src="https://github.com/user-attachments/assets/c5167362-0289-466c-a79e-10447c37f998" />

While character-based validation is powerful in preventing traditional injection-based vulnerabilities such as SQL injection or Cross-Site Scripting, its usefulness is limited in an LLM-based context. For some targeted attacks, such as prompt injection, character-based validation is often ineffective because the respective prompt injection payloads often only consist of alphanumeric characters. Thus, limiting the type of special characters in the user input does not impede these attack vectors. On top of that, character-based validation can significantly affect the user experience. Since many LLM applications implement an interaction between users and the model based on free text without any restrictions, user input and LLM-generated responses need to contain special characters to convey relevant information. These special characters can include single quotes for quotation and angular brackets for equations or comparisons. Thus, limiting the character set for inputs or outputs often has only a limited mitigating effect while significantly reducing the user experience. Thus, most of the time, character-based validation is not a popular validator. However, there are use cases where it can be combined with other types of validation to prevent a variety of attack vectors effectively.
