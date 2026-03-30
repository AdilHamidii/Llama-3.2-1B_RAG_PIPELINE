Llama-3.2-1B Sovereign RAG Pipeline (AWS Stack)
Status: Under Development. Architecture and tech stack are subject to change based on ongoing optimization benchmarks and budget limitations ( broke student :p )

This project implements an efficient, event-driven Retrieval-Augmented Generation (RAG) pipeline. It utilizes the Llama-3.2-1B model to provide secure document intelligence within a scalable AWS infrastructure.

The objective is to deliver a Sovereign AI experience, ensuring sensitive data remains within a private VPC while leveraging serverless components for cost-effective scaling.

Architecture Overview
The pipeline consists of two primary workflows: Automated Ingestion and Real-Time Inference.

1. Ingestion Flow
Storage: Documents are uploaded to Amazon S3.

Compute: AWS Lambda triggers upon file upload.

Processing: Lambda performs text extraction and semantic chunking.

Embedding: Text chunks are transformed into vectors using the BGE-M3 model (via Lambda layers or Amazon Bedrock).

Vector Store: Vectors and metadata are stored in Amazon RDS (PostgreSQL) using the pgvector extension.

2. Inference Flow
Host: Llama-3.2-1B runs on an Amazon EC2 (G-series) instance for low-latency, private inference.

Orchestration: A FastAPI backend manages the RAG logic:

Converts user queries into vectors.

Executes a similarity search in RDS/pgvector.

Injects retrieved context into the Llama-3.2-1B prompt.

Streams the grounded response to the client.
