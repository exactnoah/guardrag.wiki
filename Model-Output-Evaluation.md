A common method is to use llm-as-a-judge, where you use the model/a separate model to judge the outputs for hallucinations/issues. Some potential eval projects we can use: 
   https://github.com/confident-ai/deepeval?tab=readme-ov-file
   https://github.com/langchain-ai/langchain?tab=readme-ov-file

deepeval looks to be a very robust tool specifically for evaluations but uses an apache 2.0 license and thus would require some slight changes if used. Looks to be the easiest to implement for what we want and appears on initial glance rather plug and play.
langchain is a more generalized resource but doesn't have the same license concern but will need a bit more research and experimenting.