# Lab: Build an MCP Client

This repository contains a backend and architecture engineering laboratory project focused on building an **MCP (Model Context Protocol) Client** capable of connecting to an MCP server, discovering tools, managing context, and executing LLM reasoning loops over localized data.

## 🎯 Project Objective

The goal of this lab is to establish a client-side implementation of the Model Context Protocol. The application acts as an orchestrator that initiates handshakes with MCP servers, discovers available server tools, handles user session state, and queries an external LLM using injected context, allowing automated agents to dynamically fetch restaurant listings or process text reviews.

## 📁 Repository Structure

* **`client.py`**: The primary application orchestration client that manages the server connection, handles tool discovery calls, formats downstream LLM payloads, and processes asynchronous network streams.
* **`server.py`**: The companion MCP server component used to supply the localized dataset tools during integration testing loops.
* **`test.py`**: Functional test script engineered to validate protocol handshakes, verify tool call outputs, and check operational reliability.
* **`California-Culinary-Map.txt`**: Unstructured contextual text file containing regional food location information.
* **`structured-restaurant-data.json` & `augmented-user-review.json`**: Tabular JSON database files supporting tool operations.
* **`.theia/`**: Cloud environment configuration workspace settings for code formatting and testing variables.

## 🛠 Technologies Used

* **Language Core:** Python 3.x
* **Protocol Standard:** Model Context Protocol (MCP SDK)
* **Data Formatting:** JSON, Asynchronous I/O (`asyncio`)
* **AI/LLM Architecture:** Large Language Model API wrappers (e.g., Anthropic Claude API or OpenAI GPT)

## 🚀 Installation and Execution

### Local Environment Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Lab-Build-an-MCP-Client
   ```

2. **Install systemic ML and protocol packages:**
   ```bash
   pip install mcp requests openai
   ```

3. **Verify the implementation:**
   Run the verification script to execute an integration run between the client, server mock, and data layer:
   ```bash
   python test.py
   ```

4. **Launch the protocol client application:**
   ```bash
   python client.py
   ```

## 📈 Demonstrated Skills

* **Advanced AI System Orchestration:** Programming client-side control applications that handle deep protocol boundaries to inject external tool contexts directly into LLM prompts.
* **Asynchronous Software Development:** Handling multi-stage server-client network transactions cleanly using Python's asynchronous thread models.
* **Enterprise Tool Integration:** Mastering upcoming connectivity protocols (MCP) to decouple text generation tasks from underlying database structures.
