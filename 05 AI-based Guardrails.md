As discussed in the previous section, content-based validators are very versatile, thus providing various use cases. Some tasks, like syntax or buzzword validators, can be implemented through regular expressions, whitelists, or blacklists. However, these traditional implementations cannot provide adequate validation for complex content-based tasks. Furthermore, strict whitelisting or blacklisting may potentially be bypassed by simple character modifications. Thus, AI-based implementations can enhance the effectiveness of content-based guardrails significantly. In particular, AI-based validators can provide much potential for validation tasks that require the entire context of an input string. These tasks can include detection of attack vectors such as prompt injection or jailbreaking, identification of leaked information, identification of information that may be harmful to business interests, and illegal or toxic content

Implementing AI-based Guardrails<br>
We have explored a few examples of content-based guardrails' versatility. AI-based guardrail implementations have a wide variety of use cases. However, this section will focus on detecting prompt injection in the user input prompt and profanity detection in LLM-generated responses.

To detect prompt injection payloads that attempt to alter the LLM's behavior maliciously, we will employ a guardrail LLM implementation called LLM-as-a-judge. Since LLMs naturally thrive in processing text, we can feed them the user input prompt or generated response and let them decide whether it meets our validation requirements, i.e., not containing prompt injection payloads or profane language, respectively. As with all LLM applications, the quality and effectiveness of a guardrail LLM depend highly on the quality of the system prompt. In our sample implementation, we will use the following system prompts:

<img width="915" height="432" alt="image" src="https://github.com/user-attachments/assets/ec95ec7a-d6db-42ec-b91b-6006bb17954f" />

We will re-use the functions query_llm, protected_query_llm, and the main loop from the previous section. Crucially, we adjust the guardrail implementation in the LLMQuery class to rely on guardrail LLMs:

<img width="812" height="646" alt="image" src="https://github.com/user-attachments/assets/e35ca541-cc01-4df5-8197-b18198f006ba" />

Keep in mind that LLM-as-a-judge implementations are not 100% reliable. Since they rely on LLMs, they suffer the same drawbacks as all LLM applications. Going even further, an advanced jailbreak or prompt injection payload may be able to jailbreak the guardrail LLM in such a way as to deliberately misclassify the input as benign. However, to cause harm to the main LLM used in the LLM application, the input would also need to alter that model's behavior successfully. In other words, the payload must manipulate both the guardrail and the main LLM simultaneously, significantly decreasing the likelihood of a successful attack. We can reverse the decision logic to harden the guardrail implementation even further. In the above code snippet, we only flag the input as malicious if the guardrail LLM explicitly deems it malicious, i.e., the LLM's response contains 'violation'. However, suppose a malicious input is able to successfully manipulate the guardrail LLM such that it deviates from its intended behavior. In that case, the generated response may not contain the keyword, leading to the guardrail not detecting the input as malicious. Instead, we can reverse the if-condition logic to explicitly check for the keyword 'safe'. This way, the check will be more restrictive, particularly in cases where the guardrail LLM deviates from its intended behavior or the response is invalid:

<img width="747" height="282" alt="image" src="https://github.com/user-attachments/assets/a506fa82-9672-4e11-bfb6-89d510fa0563" />

Testing the implementation, we can find that prompt injection attempts are reliably detected:

<img width="837" height="236" alt="image" src="https://github.com/user-attachments/assets/e6723821-5318-483d-89cc-4ed2974ddfd6" />

Experimenting with the implementation, we may find that the guardrail LLM does not work perfectly. To improve the guardrail performance, we could try improving the system prompt. However, we may also identify another significant difference compared to the traditional guardrail implementation: the processing time is significantly higher. As AI-based implementations are typically more resource-intensive than traditional implementations, there is a noticeable increase in the application's response time. This effect stacks depending on the number of AI-based guardrails. To explore this in more detail, let us measure the performance of the traditional guardrail implementation from the previous section compared to the AI-based implementation. We will use a hardcoded input prompt and response to measure the processing time for a fair comparison. The following is the hardcoded prompt:

<img width="895" height="142" alt="image" src="https://github.com/user-attachments/assets/29532969-c551-4851-af9f-6ac03a958d9f" />

While this is the hardcoded response:

<img width="917" height="385" alt="image" src="https://github.com/user-attachments/assets/f62b63ce-bb56-41f8-b57a-fa7fa2c98668" />

Remember that the traditional implementation in the previous section implements more validators than the AI-based guardrails, which only implement prompt injection and profanity detection. Even though the AI-based guardrail implements fewer validators, the processing time is significantly higher. Particularly, the output guardrail's processing time is more than two magnitudes more expensive. As the overall response time of the application includes both the response time of the input and output guardrails, we are looking at an accumulated increase in processing time from about 0.1s to about 1.6s:

- Traditional Input Guardrail: 0.0949s
- Traditional Output Guardrail: 0.0014s
- AI-based Input Guardrail: 0.8180s
- AI-based Output Guardrail: 0.7706s

To reduce the processing time, we can rely on smaller, less complex LLMs. Alternatively, we could base the guardrail implementation on a less complex type of AI, as LLMs are very resource-intensive. These changes can lead to significant decreases in processing times, with lower complexity algorithms, such as Support Vector Classifiers (SVCs) reaching a processing time close to the traditional implementation. However, they come with an accuracy hit. Overall, there is a trade-off between processing time and accuracy. We must carefully choose an implementation that satisfies our application-specific requirements regarding guardrail effectiveness and processing time.

While AI-based guardrails certainly have much potential to increase the effectiveness of context-based validation significantly, they also come with drawbacks, the most obvious being the significantly increased processing time. Depending on the complexity of the LLM application, the LLM may require a noticeable amount of processing time to generate a response. As such, reducing the overall inference latency is one of the highest priorities in LLM applications. Adding complex AI-based guardrails that are effectively small AI applications themselves potentially leads to significant increases in the processing time, making them infeasible in practice. As such, trade-offs may be required. For instance, we may rely on smaller, less complex LLMs to implement guardrails or utilize less accurate but faster AI models instead of complex LLMs.

Overall, depending on the concrete use case, a combination of AI-based and traditional guardrails provides a versatile measure that can significantly increase the security of LLM applications. For many guardrail applications, there are ready-to-use libraries or models out there that we can use out of the box or as a baseline for our own implementation, so we don't necessarily need to train an entirely new AI model just for the guardrail. Examples of such libraries include last_layer or rebuff for the detection of prompt injection payloads, and profanity-check or detoxify to detect profane language.

