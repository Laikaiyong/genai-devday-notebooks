# MongoDB GenAI Developer Day Notebooks
This repository contains all the workshops delivered at MongoDB's GenAI Developer Days. To find Developer Days happening in your city, check our [Events](https://www.mongodb.com/events) page. 

## AI Agents lab in Codespaces

Open the [exercise notebook](labs/ai-agents-lab.ipynb) or [solution notebook](solutions/ai-agents-lab.ipynb) in the Codespaces editor and select the Python 3.13 kernel. Codespaces installs the Python dependencies and starts MongoDB Atlas Local. Run Step 1 to load the flight and listing data.

Set `GEMINI_API_KEY` as a Codespaces secret for the agent. Set `VOYAGE_API_KEY` for the long-term memory section. Codespaces supplies the local `MONGODB_URI`.

For the optional MCP demo, run the MongoDB MCP Server cells in the notebook. Codespaces provides Node.js 24. Rebuild an existing Codespace to pick up the Node.js configuration.
