## Known Bugs

* daopi - chatbot does not always pull correct info from alienworlds endpoints, we need a smarter llm or need to train one ourselves. 
* miningapi - chatbot does not always pull correct info from alienworlds endpoints, we need a smarter llm or need to train one ourselves. 

## Future Upgrades

* Convert from needing a prefix to adding slash commands improved user experience. https://discordjs.guide/creating-your-bot/slash-commands.html
* Update the queue system to support multiple llms for the same type of requests. 
* Train a LLM to improve accuracy and reduce errors for API data retrieval requests or database queries. This would also allow us to become more decentralized and switch from the paid OpenAI gtp model to our custom-trained model.
* Incorporate additional documents into the document retrieval tool to broaden the scope of requests that can be answered. 
* Test and possibly upgrade to langchain using the database directly for queries instead of using the alienworlds doa and mining apis. 

## Selected for Next Deployment v1.1.0

* Add ci pipelines for testing and possibly deployment. Setup dev branch. 
* Add commitlint as seen https://www.freecodecamp.org/news/how-to-use-commitlint-to-write-good-commit-messages/ 
* Add changelog support as seen https://github.com/conventional-changelog/standard-version
* Add prettier pre-commit hook
* Update README with database setup instructions.
* Add support for Mission Control and add their documents. 
* Add error handling to database calls, return safely, and ping admins on discord. 