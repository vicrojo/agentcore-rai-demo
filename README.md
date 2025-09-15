# AgentCore RAI Demo - Bedrock Guardrails

## Project Description
This project demonstrates implementing Amazon Bedrock Guardrails in a multi-agent AI system using AWS CDK for infrastructure deployment and programmatic integration through Parameter Store. It showcases how to add comprehensive content filtering, topic restrictions, and PII protection to AI agents while maintaining operational flexibility.

## Importance
AI safety is critical for production systems. This implementation provides:
- **Content Safety**: Prevents generation of harmful, inappropriate, or dangerous content
- **Data Protection**: Blocks processing of sensitive personal information (PII)
- **Compliance**: Ensures AI outputs meet organizational and regulatory standards
- **Scalability**: Centralized guardrail management across multiple agents
- **Auditability**: Comprehensive logging and monitoring of blocked content

## Architecture
```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   User Input    │───▶│   AgentCore      │───▶│ Agent Selection │
└─────────────────┘    │   Orchestrator   │    └─────────────────┘
                       └──────────────────┘             │
                                                        ▼
                    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
                    │ Orchestrator    │    │ Research Agent  │    │ Coding Agent    │
                    │ Agent           │    │ + Tools         │    │ + Tools         │
                    │ + Tools         │    │ - Web Search    │    │ - Code Gen      │
                    │ - Task Planning │    │ - Data Analysis │    │ - Code Review   │
                    │ - Coordination  │    │ - Information   │    │ - Testing       │
                    └─────────────────┘    │   Gathering     │    │ - Debugging     │
                             │             └─────────────────┘    └─────────────────┘
                             │                      │                       │
                             ▼                      ▼                       ▼
                    ┌─────────────────────────────────────────────────────────────┐
                    │              Parameter Store Guardrail Config              │
                    │  /agentcore/guardrails/orchestrator/id                     │
                    │  /agentcore/guardrails/research/id                         │
                    │  /agentcore/guardrails/coding/id                           │
                    └─────────────────────────────────────────────────────────────┘
                                                   │
                                                   ▼
                                      ┌─────────────────────┐
                                      │ Bedrock Guardrails  │
                                      │ - Content Policies  │
                                      │ - Topic Policies    │
                                      │ - Word Policies     │
                                      │ - PII Policies      │
                                      └─────────────────────┘
                                                   │
                                                   ▼
                                      ┌─────────────────────┐
                                      │ Bedrock Model       │
                                      │ (Claude/Titan)      │
                                      └─────────────────────┘
                                                   │
                                                   ▼
                                      ┌─────────────────────┐
                                      │ Filtered Output     │
                                      └─────────────────────┘
```

## Prerequisites
- [ ] System requirements
- [ ] AWS account setup
- [ ] Package managers

## Library Requirements
- [ ] guardrails-stack dependencies
- [ ] strands-agent dependencies

## AWS Permissions
- [ ] CDK deployment permissions
- [ ] Runtime permissions
- [ ] Private data restrictions

## Installation
- [ ] Deploy guardrails stack
- [ ] Setup strands-agent with uv

## AgentCore Commands
- [ ] Deployment commands
- [ ] Monitoring commands

## Guardrail Examples
- [ ] Safe interactions
- [ ] Blocked interactions

## Configuration
- [ ] Content policies
- [ ] Parameter Store integration

## Troubleshooting
- [ ] Common issues
- [ ] Verification commands
