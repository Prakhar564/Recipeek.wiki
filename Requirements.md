# Requirements

## Functional Requirements

- The system shall allow users to input a list of ingredients they have on hand via text or photo upload
- The system shall maintain user profiles containing dietary preferences and restrictions
- The system shall access a database of recipes tagged with metadata like ingredients, nutrition info, etc.
- The system shall generate personalized recipe recommendations matched to the user's available ingredients and preferences  
- The system shall integrate with grocery delivery APIs to enable ordering missing ingredients
- The system shall provide step-by-step instructions and guidance for each recommended recipe

## Non-Functional Requirements 

- The system shall be available 24/7 with minimal downtime
- The system shall be able to support up to 1000 concurrent users 
- The response time for recipe recommendations shall be under 5 seconds for 95% of requests
- The system shall ensure data privacy and security for user information
- The system shall have an intuitive, easy-to-use interface suitable for novice computer users

## Constraints

- The system must be built using Python and React
- The system must run on AWS free-tier services
- The initial version must be developed with a budget under $100

