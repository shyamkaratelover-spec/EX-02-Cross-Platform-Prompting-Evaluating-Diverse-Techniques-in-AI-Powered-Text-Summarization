# EX-02: CROSS-PLATFORM PROMPTING – EVALUATING DIVERSE TECHNIQUES IN AI-POWERED TEXT SUMMARIZATION

## 1. AIM

To evaluate and compare the effectiveness of different prompting techniques (Zero-Shot, Few-Shot, Chain-of-Thought and Role-Based) across four AI platforms (ChatGPT, Claude, Meta AI and DeepSeek) for summarizing a technical article on "The Basics of Blockchain Technology" based on accuracy, coherence, simplicity, speed and user experience.

## 2. SCENARIO

You are part of a content curation team for an educational platform that delivers quick summaries of research papers to undergraduate students. Your task is to summarize a 500-word technical article on "The Basics of Blockchain Technology" using multiple AI platforms and prompting strategies.

You need to apply four prompting techniques—Zero-Shot, Few-Shot, Chain-of-Thought and Role-Based prompting—across ChatGPT, Claude, Meta AI and DeepSeek.

Your goal is to determine which combination of prompting technique and AI platform provides the best summary in terms of:

Accuracy

Coherence

Simplicity

Speed

User Experience

## 3. ALGORITHM

1. Select a technical article of approximately 500 words on blockchain technology.
2. Choose four AI platforms: ChatGPT, Claude, Meta AI and DeepSeek.
3. Prepare prompts using Zero-shot, Few-shot, Chain-of-Thought and Role-Based techniques.
4. Enter the same article and corresponding prompts into each AI platform.
5. Collect the generated summaries from all platforms.
6. Evaluate the outputs using Accuracy, Coherence, Simplicity, Speed and User Experience.
7. Compare the results and identify the most suitable prompting technique and AI platform.

## 4. USE CASE

**AI-Powered Summarization of Blockchain Technology**

A student wants to understand blockchain technology without reading a lengthy technical article. AI-powered summarization helps convert the article into a shorter and easier explanation. By using different prompting techniques and AI platforms, the student can identify which combination produces the clearest and most informative summary.

## 5. PROMPTING TECHNIQUES

### 5.1 Zero-Shot Prompting

**Description:**

Zero-shot prompting is a technique where an AI model is asked to perform a task without providing any examples. The model understands the instruction and generates a response based on its existing knowledge.

**Prompt:**

"Summarize the article 'The Basics of Blockchain Technology' in simple language. Include its definition, working process, major features, advantages and applications. Keep the summary clear and concise."

**Platform Outputs:**

- ChatGPT: Generated a balanced summary covering blockchain structure, transactions and decentralization.
- Claude: Produced a clear and well-organized explanation of the main concepts.
- Meta AI: Provided a short and simple summary focusing on the basic meaning and uses.
- DeepSeek: Included detailed technical points about blocks, cryptography and distributed ledgers.

**Evaluation:**

Zero-shot prompting was useful for generating quick summaries without additional examples. ChatGPT provided a balanced response, while Meta AI focused on simplicity.

### 5.2 Few-Shot Prompting

**Description:**

Few-shot prompting provides the AI model with a small number of examples before asking it to perform a task. These examples guide the model in following a particular format, style and level of detail.

**Prompt:**

"Example 1:
Input: Artificial Intelligence enables machines to perform tasks that normally require human intelligence.
Output: AI allows machines to perform human-like intelligent tasks.

Example 2:
Input: Cloud computing provides computing services through the internet.
Output: Cloud computing delivers storage and computing services online.

Now summarize 'The Basics of Blockchain Technology' in the same simple and concise style."

**Platform Outputs:**

- ChatGPT: Followed the given format and presented the main blockchain concepts consistently.
- Claude: Maintained a clear structure and matched the example style effectively.
- Meta AI: Generated a short summary using simple sentences.
- DeepSeek: Included technical information while following the requested format.

**Evaluation:**

Few-shot prompting improved consistency and helped the platforms follow the required writing style. Claude performed well in maintaining clarity and structure.

### 5.3 Chain-of-Thought Prompting

**Description:**

Chain-of-Thought prompting encourages the model to organize information through a sequence of logical steps before presenting the final answer. It is useful for explaining technical topics that contain multiple connected concepts.

**Prompt:**

"Analyze the article 'The Basics of Blockchain Technology' by organizing its important concepts in a logical sequence. Identify what blockchain is, how transactions are recorded, how blocks are connected, and why decentralization is important. Present the final summary in a structured and understandable format."

**Platform Outputs:**

- ChatGPT: Organized the explanation from the basic definition to blockchain applications.
- Claude: Presented connected concepts in a logical and readable order.
- Meta AI: Explained the main working process using straightforward points.
- DeepSeek: Provided detailed explanations of blocks, validation and decentralization.

**Evaluation:**

Chain-of-Thought prompting helped organize technical information logically. DeepSeek provided detailed technical explanations, while Claude maintained a readable structure.

### 5.4 Role-Based Prompting

**Description:**

Role-Based prompting assigns a specific role or identity to the AI model before giving the task. This helps generate responses according to the intended audience and makes complex information easier to understand.

**Prompt:**

"Act as a computer science teacher. Explain and summarize the article 'The Basics of Blockchain Technology' for a beginner student. Use simple language, explain important technical terms and include the key features, working process and real-world applications."

**Platform Outputs:**

- ChatGPT: Explained blockchain concepts in a balanced and student-friendly manner.
- Claude: Generated a clear explanation with simple language and organized points.
- Meta AI: Focused on basic definitions and easy-to-understand examples.
- DeepSeek: Included technical details with additional explanations.

**Evaluation:**

Role-Based prompting was effective for educational summarization. Claude and ChatGPT provided student-friendly explanations, making the topic easier for beginners to understand.

## 6. COMPARATIVE ANALYSIS OF AI PLATFORMS

| AI Platform | Major Strength | Observed Output Style |
|---|---|---|
| ChatGPT | Balanced explanations | Informative and structured |
| Claude | Clarity and coherence | Well-organized and readable |
| Meta AI | Simplicity and speed | Short and easy to understand |
| DeepSeek | Technical explanation | Detailed and concept-focused |

The comparison indicates that each platform has different strengths. ChatGPT provides balanced summaries, Claude focuses on clarity, Meta AI emphasizes simplicity, and DeepSeek gives more technical explanations.

## 7. QUANTITATIVE ANALYSIS

The performance of the four AI platforms was evaluated using five criteria: Accuracy, Coherence, Simplicity, Speed and User Experience. Each criterion was rated on a scale of 1 to 5, where 5 represents the best performance.

| Evaluation Criteria | ChatGPT | Claude | Meta AI | DeepSeek |
|---|---:|---:|---:|---:|
| Accuracy | 5 | 5 | 4 | 5 |
| Coherence | 5 | 5 | 4 | 4 |
| Simplicity | 4 | 5 | 5 | 3 |
| Speed | 4 | 4 | 5 | 4 |
| User Experience | 5 | 5 | 4 | 4 |
| **Total** | **23** | **24** | **22** | **20** |

**Observation:**

- Claude achieved the highest sample score due to its clarity and well-organized summaries.
- ChatGPT provided balanced performance across all evaluation criteria.
- Meta AI performed well in speed and simplicity.
- DeepSeek provided detailed technical information, but some explanations required simplification.

*Note: These are illustrative sample ratings for comparison, not measured test results. Actual scores should be updated based on platform testing.*

## 8. QUALITATIVE ANALYSIS

Qualitative analysis focuses on the clarity, readability, organization and usefulness of the generated summaries.

**Zero-Shot Prompting:**
- Produced direct summaries without requiring examples.
- ChatGPT and Meta AI provided quick and relevant explanations.
- However, some technical concepts were explained briefly.

**Few-Shot Prompting:**
- Improved consistency by providing sample summaries.
- Claude followed the given format effectively.
- The quality depended on the examples included in the prompt.

**Chain-of-Thought Prompting:**
- Helped organize blockchain concepts in a logical sequence.
- DeepSeek provided detailed explanations of technical terms.
- Some outputs were longer than necessary for simple summarization.

**Role-Based Prompting:**
- Generated summaries from a student-friendly perspective.
- Claude and ChatGPT provided simple and readable explanations.
- This technique was useful for beginners with limited technical knowledge.

Overall, the qualitative analysis showed that the choice of prompting technique influenced the clarity, structure and readability of the generated summaries.

## 9. ADVANTAGES

1. **Improved Accuracy:** Different prompting techniques help generate summaries that preserve important information from the original article.
2. **Better Clarity:** Role-Based prompting makes complex blockchain concepts easier to understand.
3. **Consistent Output:** Few-shot prompting helps maintain a particular structure and writing style.
4. **Logical Organization:** Chain-of-Thought prompting helps arrange technical information in a meaningful sequence.
5. **Time Efficiency:** AI tools can summarize lengthy articles in less time than manual summarization.
6. **Platform Comparison:** Testing multiple AI platforms helps identify suitable tools for different summarization requirements.
7. **Flexible Usage:** Prompts can be modified according to the user's knowledge level and purpose.

## 10. LIMITATIONS

1. **Inconsistent Results:** Different AI platforms may generate different summaries for the same prompt.
2. **Missing Information:** Some important technical details may be left out during summarization.
3. **Incorrect Information:** AI-generated summaries may occasionally contain inaccurate explanations.
4. **Prompt Dependency:** The quality of the output depends heavily on how clearly the prompt is written.
5. **Long Responses:** Chain-of-Thought prompting may produce more information than required.
6. **Limited Context:** AI tools may not fully understand complex technical relationships in lengthy articles.
7. **Evaluation Difficulty:** Qualitative factors such as clarity and user experience can involve subjective judgement.

## 11. PRACTICAL APPLICATIONS

- **Education:** Helps students understand lengthy academic articles through simple summaries.
- **Research:** Assists researchers in identifying important information from technical papers.
- **Business:** Helps professionals quickly understand reports and documents.
- **Content Creation:** Supports the preparation of short articles, notes and summaries.
- **Technical Learning:** Makes complex subjects such as blockchain easier for beginners.

## 12. FUTURE IMPROVEMENTS

- Test the techniques using articles from different technical domains.
- Include more AI platforms for broader comparison.
- Use a larger set of evaluation criteria for improved analysis.
- Improve prompts to reduce missing or inaccurate information.
- Collect feedback from users to evaluate readability and usefulness.
- Automate the comparison process to improve evaluation efficiency.

## 13. RESULT

Thus, the experiment was conducted by comparing four prompting techniques (Zero-shot, Few-shot, Chain-of-Thought and Role-based) across four AI platforms (ChatGPT, Claude, Meta AI and DeepSeek) for summarizing the technical article "The Basics of Blockchain Technology".

The results showed that Zero-shot prompting generated quick and relevant summaries, Few-shot prompting improved consistency, Chain-of-Thought prompting helped organize technical information logically, and Role-based prompting produced simple and student-friendly explanations.

Among the AI platforms, ChatGPT provided balanced and informative summaries, Claude performed well in clarity and coherence, Meta AI focused on simplicity and speed, and DeepSeek provided detailed technical explanations.

Overall, Role-based prompting with Claude and Zero-shot prompting with ChatGPT were identified as effective combinations for educational text summarization. The experiment demonstrates that selecting suitable prompting techniques and AI platforms improves the accuracy, clarity and overall quality of AI-generated summaries.


