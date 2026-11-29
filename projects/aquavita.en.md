# AquaVita

AquaVita is a web app our team is developing for the second AI residency challenge. Growers enter their location, whether they already grow strawberries and, if so, how they grow them — in a field, in pots or in a greenhouse, for example. These details are kept only for the session.

## When a grower asks a question

The cultivation agent retrieves relevant passages from the growing guides and queries a weather API. If someone asks when to start growing strawberries in pots, for example, it pairs planting guidance with the forecast for their location.

## When a grower uploads a photo

The image analysis agent uses a neural network to classify a leaf as healthy, unhealthy or uncertain. Gemini reviews uncertain results. If the second assessment is still uncertain, the app asks for another photo. A healthy classification returns a short confirmation.

For an unhealthy classification, a heatmap highlights the regions that influenced the network. The system describes those regions in words and passes the description to the cultivation agent. This time, the agent searches the disease references and considers the retrieved passages alongside recent local weather. Its reply suggests possible causes and explains the evidence for each. For example, several days of intense sun could help explain marks consistent with leaf scorch.

## My contribution

I developed the cultivation agent and built its two knowledge bases. One covers strawberry growing practices. The other covers diseases and leaf symptoms. To retrieve relevant passages from each collection, I implemented a search that compares embeddings using cosine similarity.

[Back to projects](../README.en.md#selected-projects)
