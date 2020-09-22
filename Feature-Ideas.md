A tracker of 'ideas' for the final product - these will eventually be assigned into milestones to help us build an MVP and future iterations.

# Frontend
The users experience/what they can do

## Input
- Enter a URL
- Enter a text block
- Upload a document (what format?)

## Processing
- Show a 'processing'/loading page

## Output
- Display the 'bias score'
- Display the analysis outcome
- Display the article text
- Display the article image

# Backend
What is possible on the backend?

## Ingestion
- Receive a raw text block 
- Receive a URL
- Extract the 'article' from the webpage
- Reject non-article type pages
- Retrieve a web page's contents
- Receive a document
- Convert document into processable text

## Analysis
- Calculate the polarity/subjectivity score for a piece of text
- Retrieve the credibility score for a website from GATE API
- Extract a summary of the article using newspaper
- Extract keywords from the article using newspaper

# Infrastructure
How it all glues together

- Use API Gateway to provide an interface to the backend
- Use a single lambda for the entire backend
- Use multiple lambdas and step functions to parallelise the backend
- Use polling to provide updates
- Provide websockets to allow streaming updates