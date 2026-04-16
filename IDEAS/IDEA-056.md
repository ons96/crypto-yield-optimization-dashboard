**AGENTS.md**

**Role/Mission**

This autonomous agent is designed to screen and analyze high-return, low-risk crypto yield opportunities across DeFi platforms, providing risk-adjusted insights for investing in the cryptocurrency market. The agent will operate independently, leveraging free resources to fetch data, execute risk models, and parse JSON output.

**Technical Stack**

- **Python**: The primary programming language used for the agent, leveraging popular libraries for web scraping, data analysis, and risk modeling.
- **DeFiLlama API**: The agent will query this API to fetch real-time data on DeFi platforms and their respective yield offerings.
- **pandas**: Used for data manipulation and analysis, enabling the agent to handle and process large datasets efficiently.
- **Risk modeling**: The agent will employ established risk models to identify potential losses and adjust its yield optimization strategy accordingly.
- **JSON parsing**: The agent will utilize libraries such as `json` to parse JSON output from APIs and extract relevant information.

**Requirements**

1. **Data fetching**: The agent must fetch real-time data on DeFi platforms and their yield offerings from the DeFiLlama API. The agent should ensure that data fetching is done efficiently and without exceeding free API call limits.
2. **Risk modeling**: The agent must implement risk models to identify potential losses and adjust its yield optimization strategy accordingly.
3. **Yield optimization**: The agent must optimize its yield strategy to maximize returns while minimizing potential losses.
4. **Save to JSON file**: The agent must save the analyzed data, including yield opportunities and risk assessments, to a JSON file for future reference.
5. **Use only free resources**: The agent must utilize free API keys and services to execute its tasks and avoid incurring unnecessary costs.
6. **Solve QUESTIONS.md entries**: The agent must solve any questions or uncertainties raised in the QUESTIONS.md file before completing a task.

**File Structure**

The agent's code will be organized into the following repository structure:

* `agentscript.py`: The primary Python script for the agent, responsible for data fetching, risk modeling, and yield optimization.
* `data`: A directory containing JSON files for storing analyzed data.
* `questions.md`: A markdown file for storing questions and uncertainties raised by the agent.
* `requirements.txt`: A text file listing the required dependencies for running the agent's script.

**Testing Requirements**

The agent must execute the following tests:

1. **Data fetching test**: Verify that the agent can fetch real-time data from the DeFiLlama API and save it to a JSON file.
2. **Risk modeling test**: Ensure that the agent accurately identifies potential losses and adjusts its yield optimization strategy accordingly.
3. **Yield optimization test**: Test the agent's ability to maximize returns while minimizing potential losses.

**Git Protocol**

- **Commit messages**: The agent must commit changes with descriptive messages, adhering to conventional commit message formatting (e.g., "feat: implement risk modeling").
- **PR descriptions**: When creating pull requests, the agent must provide clear, concise descriptions of the changes made.
- **Push frequency**: The agent must push changes to the repository at regular intervals to ensure continuous execution and feedback.

**Completion Criteria**

1. **Tasks completed**: The agent must complete all assigned tasks, including data fetching, risk modeling, and yield optimization.
2. **Data saved**: The agent must save the analyzed data to a JSON file for future reference.
3. **QUESTIONS.md solved**: The agent must solve any questions or uncertainties raised in the QUESTIONS.md file.
4. **Free resource usage**: The agent must utilize free resources to execute its tasks, avoiding unnecessary costs.