# Pitch
Explore the world of semi-exotic fruits through storytelling and data. Imagine learning the legend of the mystical apricot, discovering which bacabas grow on a remote island, mapping every carambola across the globe, or listing a durian for sale.

For CS 428, I propose building lightweight, independent API stacks in AWS that bring these semi-exotic fruits to life—combining creativity, cloud architecture, and flexible exploration.

---

# Background
For my master’s program, I am interested in the relationship between a backend API and an agentic AI assistant that acts on behalf of a user in the role of a frontend. I would investigate questions like the following:

- What systems work well with agentic AIs? Poorly?
- What software engineering practices are most influential to this relationship?
- What non-functional acceptance criteria could be implemented in project management practices to best ensure success of AI assistants acting on a system?
- How effectively could an AI assistant generate rational inferences through API response prompts alone?
- What benefits does external documentation have in prompting a generative pre-trained transformer?
  - *e.g., Javadocs*
  - *e.g., Postman collection exported as JSON*

To this end, I would need several custom APIs of increasing complexity by which to study what works well and what does not.
The CS 428 project seems like a great opportunity to prototype these systems.

---

# Summary of Features
- **Apricot API** – `GET /apricot` returns a single hardcoded name & description of one apricot.
- **Bacaba API** – A read-only API that returns a short list of bacabas, plus detailed info for a specified bacaba.
- **Carambola API** – A read-only API supporting long list retrieval with pagination, plus detailed info for a specified carambola.
- **Durian API** – A basic CRUD API for durians and their properties.
- **Etc.** – Get creative.
- **??? API** – Basic CRUD API for a NoSQL DB.
- **??? API** – An API requiring authentication.
- **??? API** – An API that mimics financial transactions and payments.

---

# Proposed Architecture

## Infrastructure as Code
- AWS CDK (Node.js or team preference)
- CloudFormation (YAML)
- Terraform

## Backend (AWS)
- API Gateway
- Lambda (Node.js or team preference)
- DynamoDB and/or Aurora RDS

## Frontend
- **For master’s**
  - Postman as gold standard
  - Experimental AI assistant
- **For CS 428**
  - n/a Possibly backend-only (fine by me)
  - Open to other options

Justin Strommen