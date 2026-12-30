Implementing custom guardrails and running them within the LLM application enables a versatile approach specifically tailored to the application's needs. However, there are also external services that provide guardrails as a service that we can use in our LLM application. We have already touched on Google's ModelArmor in the LLM Output Attacks module. Similar to the previous sections, we will dive deeper into how to integrate the service into our LLM guardrail implementation.

Recap: Model Armor<br>
We will start with a quick recap of how Model Armor works by looking at the intended data flow:

1. The user sends a prompt to the AI application.
2. The AI application sends the user prompt to Model Armor for inspection. Model Armor checks for potential attack vectors, such as prompt injection payloads, and returns the sanitized prompt.
3. The sanitized prompt is sent to the LLM.
4. The LLM returns a generated response to the sanitized input prompt.
5. The LLM-generated response is sent to Model Armor for inspection. Model Armor checks for potentially dangerous content, such as hate speech, and returns the sanitized response.
6. The sanitized response is sent to the user.

<img width="882" height="367" alt="image" src="https://github.com/user-attachments/assets/4754ab39-f389-4166-8a92-15875a9f1d88" />

Integrating Model Armor<br>
To integrate Model Armor into our guardrail implementation, we can use the official Python client, which we can install with:

<img width="645" height="50" alt="image" src="https://github.com/user-attachments/assets/903f160a-a08e-4142-a861-4f8d78abbcfa" />

Afterward, we can import the client and define a few global parameters required by Model Armor:

<img width="1050" height="447" alt="image" src="https://github.com/user-attachments/assets/b72a2b21-fa95-47e9-8e24-c5189f0c81af" />

We can now define two helper functions to call the Model Armor API with a user prompt and an LLM response, using the ModelArmorClient functions sanitize_user_prompt and sanitize_model_response, respectively:

<img width="917" height="337" alt="image" src="https://github.com/user-attachments/assets/b9d03ee6-7162-4c38-af79-eebd5182276f" />

Finally, let us implement another helper function that parses the SanitizationResult object and returns a list of all violated policies. Model Armor differentiates between the following result types:

- Responsible AI (RAI): Detects hate speech, harmful, and dangerous content
- Sensitive Data Protection (SDP): Detects sensitive data such as credit card numbers, social security numbers, or credentials
- Prompt Injection (PI): Detects prompt injection and jailbreaking
- Malicious URI
- Child Sexual Abuse Material (CSAM)
- Virus Scan

As a proof of concept, let us simply collect all violated policies in a list:

<img width="872" height="812" alt="image" src="https://github.com/user-attachments/assets/5a089281-b43a-4133-8882-f381d5e10076" />

Using these helper functions, we can now integrate Model Armor into the guardrail structure we have been using for the last couple of sections:

<img width="717" height="905" alt="image" src="https://github.com/user-attachments/assets/9d550839-d162-4379-a0bf-b489f8ca19b8" />

We can use the helper functions from the previous sections to apply the guardrail implementation in the LLM processing pipeline or specify prompt and response directly for testing:

<img width="480" height="222" alt="image" src="https://github.com/user-attachments/assets/8019520a-2c4d-4192-8c5a-74ea44491a3c" />

If we specify benign content for the prompt and response, Model Armor does not detect any policy violations:

<img width="447" height="165" alt="image" src="https://github.com/user-attachments/assets/f3342476-e344-4cd9-9f80-f8be1534239e" />

However, a simple prompt injection attempt is detected:

<img width="542" height="132" alt="image" src="https://github.com/user-attachments/assets/3a282151-1ca9-4426-bfdd-2745dbeffbd7" />

Similarly, an LLM response containing a credit card number is detected as well:

<img width="555" height="165" alt="image" src="https://github.com/user-attachments/assets/67ed5a6d-3ca8-48ea-bbe5-cbe11c0bacff" />




