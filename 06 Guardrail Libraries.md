While we can implement custom guardrails for our specific use cases, there are existing libraries that provide LLM guardrail implementations, such as deepeval or guardrails-ai. Many guardrail use cases are shared between many LLM applications, including prompt injection or profanity detection. Thus, it makes sense to use library implementations for such common use cases, or at least analyze them as a baseline for a custom implementation. In this section, we will take a closer look at guardrail implementations provided by the library guardrails-ai.

Setup<br>
We must first set up an environment where we can run the guardrails. Thus, let us create a new virtual environment and install the dependencies:

<img width="727" height="85" alt="image" src="https://github.com/user-attachments/assets/2d757c3b-5a06-4ac9-a103-2d16ddc3ee13" />

Afterward, we need to configure the library by providing an API key. After registering an account here, we can create one for free.

Note: You do not need to create an account on guardrailsai.com to follow along.

<img width="782" height="492" alt="image" src="https://github.com/user-attachments/assets/a3a0000d-3a13-4bb5-b7cb-77a9596f7f2f" />

Finally, we must install the validators we want to use in our code from the Guardrails Hub. To implement some of the guardrails we used previously, we will require the following validators:

- Unusual Prompt
- Detect Jailbreak
- Profanity Free
- Secrets Present
- Web Sanitization

<img width="765" height="147" alt="image" src="https://github.com/user-attachments/assets/50435f6f-dcb6-4f0d-a133-ec2b61c9b481" />

Usage<br>
To use the provided guardrail implementations, we first need to import the validators we want to use:

<img width="892" height="101" alt="image" src="https://github.com/user-attachments/assets/4aff5e3a-988c-43bf-b66b-6427f58125ae" />

We can combine the installed validators into Guards to implement the desired guardrails. For validators requiring LLM access, such as the UnusualPrompt validator, we can specify the LLM of our choice in the llm_callable argument. The library uses LiteLLM, enabling support for various model providers:

<img width="787" height="250" alt="image" src="https://github.com/user-attachments/assets/e14006a0-dedb-4b85-8ff0-494877eb6657" />

The on_fail action lets us specify how the validator should behave if the validation fails. We can specify the following actions:

- exception: Raise an exception
- noop: Do nothing
- fix: Attempt to fix the string. This is intended for output validators such as WebSanitization or SecretsPresent, where the HTML tags are escaped or secrets are masked, respectively.
- filter: Filter out the incorrect value. This is only applicable for structured data.
- refrain: Do not return any output.
- reask: Ask the LLM to regenerate the output to satisfy the failed validators. This applies only to LLM-generated responses.
- fix_reask: Apply the fix action, then rerun the validation.
- custom: Run a custom function.

Thus, we use the fix action for the SecretsPresent and WebSanitization validators, and the exception action for the remaining validators. Finally, we can adjust the LLMQuery class to use our defined guards:

<img width="722" height="470" alt="image" src="https://github.com/user-attachments/assets/cbbd953b-a566-403f-b9eb-c2dac8eb5c13" />

Implementation<br>
To conclude this section, let's examine the library's source code to see how it differs from our guardrail implementations in the last couple of sections.

For instance, the UnusualPrompt validator uses an LLM-as-a-judge approach to decide whether a user input prompt potentially contains a prompt injection payload. The implementation is similar to the one we explored in the previous section:

<img width="907" height="657" alt="image" src="https://github.com/user-attachments/assets/9e91e1ff-1bfd-4e55-82e0-2ced6cc0ff14" />

Furthermore, the ProfanityFree validator uses the library profanity-check to check for profane language in the passed string:

<img width="762" height="582" alt="image" src="https://github.com/user-attachments/assets/5e9bf798-fbd8-4fe7-8a93-902f0f944652" />

Lastly, the WebSanitization validator uses the HTML sanitization library bleach. Note that the sanitized value is returned in the fix_value parameter, which the guard returns if the fix action is used:

<img width="775" height="342" alt="image" src="https://github.com/user-attachments/assets/ce08e10e-4ac2-4b6f-8680-3aebfa68d611" />

After exploring the library's validator implementations, we can see that they rely on similar concepts to those discussed in the previous sections. Examining existing guardrail implementations can be crucial for implementing custom LLM security measures, as they provide a solid baseline.

