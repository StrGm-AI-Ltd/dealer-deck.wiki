* The dealer determines the request's importance based on the request itself.
* Meta Deck composed of low-level Decks (a Deck that wraps an OpenAI-compatible Deck for the local oMLX server and a BC-250-specific Deck server).
* Must-have: Metrics orchestration for DECK and DEALER.
* Use case for Dealer + Deck with external LLM providers: The Dealer identifies the cheapest external model capable of handling a given request (potentially using ACE data) and routes the request to that model. Can it also evaluate whether the request has been handled successfully and, if necessary, automatically reroute it to a more capable model?
* The Dealer determines the type of request and routes confidential requests exclusively to the local AI model.
* Introduce concept of user groups into the Dealer. User can be included into a group individually or by specific attribute (e.g. priority). 
* Dealer UI allows to enable/disable selected models on per user basis, user priority basis or for all users similtenuacly.
* Dealer UI allows to reorder model priorities for a group of users, individual users or all users.
* Introduce the concept of user groups into DEALER. Users can be added to a group individually or automatically based on a specific attribute (e.g. priority).
* The DEALER UI allows users to enable or disable selected models for individual users, users with a specific priority, or all users simultaneously.
* The DEALER UI allows users to reorder model priorities for a group of users, individual users, or all users.
* Dealer keeps the logs of all request and responses according to specifed log policy (e.g. for a specific amount of time). The policy could be assigned to the user individually or as part of a group.
* [IMPORTANT] Introduce the concept of budgets (money, tokens, time, etc.) for decks, models, users and user groups.
* DEALER retains logs of all requests and responses in accordance with a specified logging policy (e.g. a retention period). The policy can be assigned to individual users or inherited through group membership.
* An agent that helps configure DEALER and DECK for a specific organisation based on its use cases, examples, and other requirements.
* A publicly available demo environment with stub DECKs for external services and real (albeit budget-limited) access to local DECKs. The demo should demonstrate all features, including agent-assisted configuration.