# Overview
Recipeek is a comprehensive, interactive platform designed to enhance the cooking experience by providing personalized recipe recommendations, dietary customization, and step-by-step cooking guidance. It aims to cater to a wide range of users, from beginners to experienced cooks, by adapting to their culinary skills, dietary preferences, and available ingredients. The future vision includes integrating ingredient recognition and grocery delivery services to streamline the cooking process further.

The solution will be developed as a cloud-based application, accessible via web and mobile platforms, ensuring availability across different devices and operating systems. It will support multiple user profiles, allowing for a personalized experience for each user based on their preferences, dietary restrictions, and cooking history.

# Technology Stack
- Front-end:React Native
- Backend: Python, Django
- Hosting: AWS EC2, S3, Lambda
- Machine Learning: Computer Vision, Language Model
- APIs: Edamam, spoonacular, Openai

# Solution Design

## High-Level Context Diagram
- Users: Interact with the application through web or mobile interfaces.
- Application: Hosted on a cloud platform, it processes user inputs (e.g., dietary preferences, available ingredients) to provide recipe recommendations, cooking guidance, and integrates with grocery delivery services.
- External Services: Includes ingredient recognition services and grocery delivery APIs.
- Data Storage: Stores recipes, user profiles, preferences, and history.

![context update](https://github.com/Prakhar564/Recipeek/assets/112735692/8b6dda0d-c0e0-4aae-96f1-c0d30cbd7e6d)


## Container Diagram
Container diagram displaying the React Native frontend, python and Django backend, AWS dbs, and AWS components.

![container update](https://github.com/Prakhar564/Recipeek/assets/112735692/805677a9-cb74-4454-9c95-6503d3d76e33)



# Non-Functional Requirements 
- Usability: Intuitive UI/UX for home cooks with varying technical skill
- Performance: Real-time recipe matching and guidance
- Scalability: Ability to handle increased users and recipes
- Availability: 99% uptime service level
- Security: Encrypted data storage and transmission

# Assumptions
- Users will adopt an AI assistant for home cooking
- Cloud infrastructure can scale to support growth
- Computer vision will have adequate accuracy