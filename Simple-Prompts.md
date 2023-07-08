# Simple prompts:

1. Write concise summary of following text:
> ------Your text input------------

> Zero-Shot prompt to get summary of the input text.

2. Construct [N] important questions from the following text:
> --------Your text input------------

> Few-shots prompt to get [N] important questions from the input text.
> Helps in understanding the text better and then follow up with next prompt to get answers for those questions.

2.1. Answer the questions above
> This the follow up prompt to get answers for the questions returned in the above prompt.

3. Analyse the following text:

> ----------Your text input----------
> Helps in analysing the input text and GPT provides the clear analysis and easy to understand what's written in the input text instead of reading the entire input text.
> This is a zero-shot prompt.

3.1. Analyse the text and answer the below question:
> ------------Your questions-------------
> This is a few-shot prompt.
> Use this prompt to provide questions to GPT to answer them based on it's analysis of text input in the previous prompt.
> Helps in answering the questions you have for the input text in the previous prompt.

4. Write a [Twitter/Medium/...] post from text [with relevant hashtags|with sample code|...]
> -----------Your input text---------------

> Helps is easily create a post for Twitter / Medium/.... for the given input text.
> This is zero-shot prompt to generate a post from given text.

5. Write a email subject line with max [N] characters from the following text:
> ------------Your input text---------------

> Helps in writing a email subject line for the given input text with max [N] characters set as constrain to generate the subject line.
> This is a zero-shot prompt, if the response is not got enough then you follow up few-shot prompts to get a better result.

## Reference articles
[5 Beginner Tips For Prompt Engineering](https://www.allabtai.com/prompt-engineer-gpt3-tips/)