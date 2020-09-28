A tracker of 'ideas' for the final product - these will eventually be assigned into milestones to help us build an MVP and future iterations.

# Frontend
The users experience/what they can do

## Input
- Enter a URL
- Validate the URL format/show an error if it's not a URL
- Enter a text block
- Upload a document (what format?)

## Processing
- Show a 'processing'/loading page

## Output
- Display the 'bias score'
- Display the analysis outcome
- Display the article text
- Display the article image
- Search feature: user can type a work to check if it exists in the document

# Backend
- Receive an URL
- Validate the URL - returns an error msg in case URL in not valid
- Analyse the URL with TextBlob, outputs are:
   - Polarity (-1 to 1)
   - Subjectivity (0 to 1)
- Analyse the URL Reliability with Gate Source Credibility API ("-1" if no rating available!), outputs are:
   - URL Reliability (0 to 100)
   - Rating Source (Media Bias/Fact Check, or others)
   - URL Category (UNSpecified, left, left center, center, right center, right, pro science, Conspiracy, fake news, clickbait, Conservative, fake, Liberal, Satire, and unreliable. 
- Return the results to the Front End

## Ingestion
- Receive a raw text block 
- Receive a URL
- Validate the URL format/show an error if it's not a URL
- Extract the 'article' from the webpage
- Reject non-article type pages
- Retrieve a web page's contents
- Receive a document
- Convert document into processable text

## Analysis
- Calculate the polarity/subjectivity score for a piece of text
- Retrieve the credibility score for a website from GATE API
- Check GATE API Generic Opinion Mining (sentiment analysis - polarity, score, sarcasm, etc)
- Extract a summary of the article using newspaper
- Extract keywords from the article using newspaper
- Cross-Analysis of Docs (Spacy library)
- Extract a URL for the article image 
- Translate to a different language (get language as input)

## Output
- Generate a single 'bias score' based on output scores
- Return individual results scores

# Infrastructure
How it all glues together

- Use API Gateway to provide an interface to the backend
- Use a single lambda for the entire backend
- Use multiple lambdas and step functions to parallelise the backend
- Use polling to provide updates
- Provide websockets to allow streaming updates