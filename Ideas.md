* The dealer determines the request's importance based on the request itself.
* Meta Deck composed of low-level Decks (a Deck that wraps an OpenAI-compatible Deck for the local oMLX server and a BC-250-specific Deck server).
* Must-have: Metrics orchestration for DECK and DEALER.
* Use case for Dealer + Deck with external LLM providers: The Dealer identifies the cheapest external model capable of handling a given request (potentially using ACE data) and routes the request to that model. Can it also evaluate whether the request has been handled successfully and, if necessary, automatically reroute it to a more capable model?
* The Dealer determines the type of request and routes confidential requests exclusively to the local AI model.