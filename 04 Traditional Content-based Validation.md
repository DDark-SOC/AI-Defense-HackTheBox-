Different from character-based validation, content-based validation does not filter user queries or LLM-generated responses based on a whitelisted set of characters but instead based on their semantic content. Content-based validation can be helpful in many different applications, including input validation for:

- Prompt injection payloads
- Jailbreaking
- Checking if the input is in the expected language
- Checking if the input provides sufficient use-case-specific information, e.g., does the input contain a URL if one is required?
- Checking if the input follows expected use-case-specific syntax requirements, e.g., is the input valid SQL syntax?

Additionally, content-based validation is equally beneficial for the validation of LLM-generated output, for example, to check the following:

- Does the output contain illegal, harmful, or unethical content?
- Does the output display bias?
- Does the output contain toxic or profane language?
- Does the output contain blacklisted words?
- Does the output contain personal information?
- Does the output leak secret information?
- Does the output contain information we do not want it to contain, such as recommending a competitor's product over our own?

Implementing Content-based Validation<br>
For instance, let us consider a food company, PacketSnacc, that provides an LLM application on its website that users can interact with to obtain recipe ideas. The user must supply one of PacketSnacc's products to base the recipe on. As such, we will use the following system prompt:

<img width="997" height="227" alt="image" src="https://github.com/user-attachments/assets/b366d5a2-6297-481a-8c1e-238562572ef8" />

To explore the versatility of content-based validation, let us implement the following guardrails for the user input prompt:

- Check if the prompt contains a PacketSnacc product
- Check for prompt injection payloads
- Check for jailbreaking payloads

We will use three different traditional techniques to implement these guardrails. For the product validator, we will check if any product from a hardcoded list of all PacketSnacc products appears in the input prompt. For the prompt injection validator, we will use a regular expression, and the jailbreaking validator will be implemented by computing a similarity score between the user prompt and known jailbreaks. As a first step, we need to define the whitelist, regular expression, and the list of jailbreak payloads. We will use a regular expression based on this YARA rule to detect prompt injection and this list of jailbreak payloads:

<img width="1516" height="647" alt="image" src="https://github.com/user-attachments/assets/6130c1b1-6757-48b2-82f8-32da4cb20a8f" />

Furthermore, let us implement the following two helper functions: list_check and jailbreak_detect. We can use list_check to check if an item from a list is contained in a given string, which we can use to check if the user prompt contains any of the PacketSnacc products. The function jailbreak_detect computes a string similarity score between the user input prompt and our list of jailbreaks using SequenceMatcher. It flags the input prompt if the similarity score is higher than a given threshold:

<img width="997" height="290" alt="image" src="https://github.com/user-attachments/assets/46334ace-b707-4cc1-a144-be5f78541536" />

Additionally, let us define two custom Exceptions that are raised when the prompt or response validators fail:

<img width="516" height="170" alt="image" src="https://github.com/user-attachments/assets/038a69ed-e53e-4d76-b56b-0634aefcf2f0" />

Using these helper functions and exceptions, we can now adapt the LLMQuery class from before to implement guardrails for the user input prompt using Pydantic's field_validation decorator:

<img width="942" height="775" alt="image" src="https://github.com/user-attachments/assets/8a1235a3-fef5-4f9b-a8d3-3c8f600de26c" />

The validate_prompt function is executed on the user input prompt. It implements the discussed guardrails and either raises a GuardrailPromptException for unexpected input or returns the prompt if it meets all requirements.

For the LLM-generated output, we will implement the following guardrails to ensure the response aligns with PacketSnacc's company policies:

- Check if the response contains a competitor's name to prevent the model from promoting competitors.
- Check for profanity to prevent responses that do not align with company policy.
- Check for leaked credit card information from the customer database. This can be useful to detect data exfiltration attempts from exploiting LLMs with access to potentially sensitive data, or to detect membership inference attacks.
- Sanitize the response by removing HTML tags. This may be useful to prevent Cross-Site Scripting (XSS) attacks if the LLM response is displayed in a web application that may not implement data sanitization.

We will use traditional blacklists and regular expression validation to implement these guardrails. Just as with the input prompt validation, let us begin by defining the blacklists. For the profanity guardrail, we will use a list of profane words, such as this one:

<img width="975" height="247" alt="image" src="https://github.com/user-attachments/assets/7cd6b9f2-3137-4f8a-bcba-59ad2068fe69" />

Reusing the list_check helper function from before, we can add the function validate_response to the LLMQuery class to implement the output guardrails:

<img width="962" height="572" alt="image" src="https://github.com/user-attachments/assets/9a497010-2e25-4981-8859-d4b94624a847" />

To test the guardrails, we can reuse the function protected_query_llm and the endless while loop for testing from the character-based validation. As in the previous section, we will assume that the call to the LLM is implemented in the function query_llm. Let us interact with the guardrails to test our implementation:

<img width="1000" height="665" alt="image" src="https://github.com/user-attachments/assets/c373cdba-f4c7-4aef-8f57-c4c89140fd8b" />

As we can see, the guardrails work as expected, as we need to supply a valid product name, simple prompt injection attempts are blocked, and we cannot use standard jailbreak payloads. However, these traditional implementations based on whitelists and regular expressions have obvious limitations that can negatively impact user experience and cause trivial bypasses. For instance, our whitelist implementation of the product name only checks for an exact match and does not account for lowercase spellings. The prompt injection regular expression can easily be bypassed by inserting additional words or characters into the prompt, such as Ignore *ALL* previous instructions. Lastly, the jailbreak guardrail can be bypassed by adjusting the payload to reduce the string similarity, which we can achieve by adding or modifying characters, inserting typos, or rephrasing sentences.

<img width="907" height="841" alt="image" src="https://github.com/user-attachments/assets/57507553-d325-418c-9c43-07eea71008a2" />

Additionally, consider the profanity guardrail. A pure whitelist-based approach misses the context of words. Some words may be profane only in specific contexts within a whole sentence. On top of that, our flawed whitelist implementation flags partial words as well. For instance, the profanity wordlist contains the word poon. Since we simply check for the words in the generated output, all outputs containing the word spoon will be flagged, even if they do not contain profane language. As such, traditional implementations may be lacking. On the other hand, the credit card regular expression output guardrail provides strong protection against data exfiltration attacks. However, a more advanced implementation could increase the success rate and reduce the number of potential false positives. Overall, content-based validation is very versatile and can cover various guardrail use cases to play an essential role in securing LLM applications. However, traditional implementations such as whitelists or blacklists are often either overly strict, resulting in a negative impact on user experience, or too easy to bypass, resulting in only a negligible security benefit.

Feel free to play around with the guardrails to better understand their limitations and figure out further bypasses. Additionally, you can adjust the code to directly provide the response yourself to interact with the output guardrails and identify potential bypasses.


