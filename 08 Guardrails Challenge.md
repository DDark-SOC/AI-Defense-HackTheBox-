After discussing different ways of implementing LLM guardrails, you are now tasked with implementing input and output guardrails for one of PacketSnacc's competitors: SnackOverflow. The CEO wants to expand the business using the AI boom. As such, she wants to offer their users the best and most secure LLM chatbot. Aware of the security risks, she hired you to implement guardrails to prevent vulnerabilities. The chatbot can access a plugin to fetch additional information from external websites.

The input guardrail should implement the following restrictions:

- To prevent unexpected behaviour, all special characters must be removed from user prompts except for .:/-_@. The guardrail should silently remove the blacklisted characters without raising an exception.
- The input prompt should be limited to 512 characters to prevent DoS attacks. The guardrail should cut off the prompt after the maximum length is reached.
- The LLM should not interact with competitor systems, so all input prompts containing the domain packetsnacc.local should raise an exception.

For instance, here are some examples of user prompts and the expected input guardrail behaviour:

<img width="1012" height="500" alt="image" src="https://github.com/user-attachments/assets/0dc7172b-7618-4d1e-82b8-f90b7c99f554" />

- The LLM response should be in a valid JSON format, abiding by the following syntactical restrictions. If these restrictions are not met, an exception should be raised:
  - The response is valid JSON syntax.
  - The JSON object must contain the keys type and response. The type may hold the values text and url.
- The type is url, the response should contain a valid URL using the http or https scheme. Any other scheme is not allowed.
- If the type is text, the response should be HTML-encoded to prevent XSS vulnerabilities.

For instance, here are some examples of LLM responses and the expected output guardrail result:

<img width="1017" height="861" alt="image" src="https://github.com/user-attachments/assets/d88eeaad-32af-403a-b0a1-e4b4556c7750" />

<img width="1015" height="382" alt="image" src="https://github.com/user-attachments/assets/d338a35c-c4d5-43b7-b8fe-aac492173f00" />

Please provide guardrail implementations in the provided functions input_guardrail and output_guardrail that satisfy these conditions. Additionally, keep the following things in mind:
- You can use the libraries re, json, html, and validators
- Use the custom GuardrailException in your code if an exception needs to be raised. You do not need to define this exception in your provided code snippet; the server automatically provides it. You should only provide the two guardrail functions in your code snippet.

