# Interesting stuff

```mermaid
graph TD;
   Business question <--> Data exploration
   Data exploration <--> Data preparation
   Data preparation --> Modeling
   Modeling --> Evaluation
   Evaluation --> Deployment
   Evaluation --> Business question
   Deployment --> Business question
```