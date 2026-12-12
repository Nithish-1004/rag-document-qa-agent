# RAG Document Q&A Agent

Status: work in progress (started December 2026)

A question-answering agent over PDF documents, built to learn and practice retrieval-augmented generation (RAG) and agent design.

## Planned stack

- Python
- LangGraph for the agent (retrieval, answering and answer-checking nodes)
- ChromaDB as the vector database
- MCP (Model Context Protocol) server for a document-search tool
- pytest and a golden dataset for evaluation

## Roadmap

- [ ] Load and chunk PDF documents into ChromaDB
- [ ] Compare chunk sizes and two embedding models
- [ ] Build the LangGraph agent
- [ ] Expose document search as an MCP tool with retry and error handling
- [ ] Add pytest unit tests and a golden question-answer dataset
- [ ] Report results in this README
