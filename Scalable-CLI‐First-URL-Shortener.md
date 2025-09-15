# Scalable CLI-First URL Shortener (ShortenCLI?)

## Pitch  
This project will develop a cloud-hosted URL shortener demonstrating principles of scalability with a polished **command-line interface (CLI)**. This gives developers and teams a fast, scriptable, and reliable way to generate and manage short links at scale, while practicing the fundamentals of cloud scalability.  

## Summary of features  
- **Shorten links instantly**: Generate unique, collision-resistant short URLs.  
- **Robust CLI tool**: Create, list, update, and delete short links directly from the terminal.  
- **Bulk operations**: Import/export links in CSV/JSON for automation and team workflows.  
- **Custom slugs**: Reserve memorable keywords when desired.  
- **Scalable backend**: Handle high read/write traffic with caching and queues.  

## Possible Architectures  
- **Frontend**: Command-line client (Go or Python), distributed as a single binary.  
- **Backend**:  
  - API Gateway (HTTP endpoints)  
  - AWS Lambda (business logic)  
  - DynamoDB (short link store)  
  - CloudFront (cache redirects, handle spikes in traffic)  
