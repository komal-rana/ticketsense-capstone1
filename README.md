# TicketSense

An LLM service for the order desk of Kartly, a fictional Indian online shop. It labels each customer message,
resolves routine order tickets with tools, checks every reply against the order records, and passes the ticket to a
person when it is unsure.

## Results

| Measure | Result |
|---|---|
| Intent accuracy on 60 TEST tickets, small model (chosen) | 0.867 |
| Intent accuracy on 60 TEST tickets, large model | 0.933 |
| Cost per 1,000 tickets, small / large | $0.111 / $0.259 |
| Agent action accuracy on 32 tickets | 0.906 |
| Unverified facts sent / policy violations | 0 / 0 |
| API tests | 5/5 |

## How to run

1. Put a Groq API key in a `.env` file: `GROQ_API_KEY=your_key`
2. Install `python-dotenv` and open `ReferenceNotebookForProject.ipynb`.
3. Choose Run All. The first run takes about an hour on Groq's free plan; later runs use the saved answers.
