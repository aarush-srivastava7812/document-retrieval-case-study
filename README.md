# Document retrieval system

An internship case study about developing a document retrieval backend locally, exercising it through a separate chat client, and adapting the backend for server deployment.

## My work

I worked on the backend in a local development environment and adapted it for the server environment. I used a separate local chat client to send requests and inspect the responses while developing and demonstrating the system.

The chat client gave me a way to check behavior from the caller’s perspective. A response could look plausible while using the wrong source or missing a condition in the input. Checking the answer alongside the relevant text makes those errors easier to spot.

## System overview

```mermaid
flowchart LR
    D["Source documents"] --> P["Parse and split text"]
    P --> I["Searchable index"]
    C["Local chat client"] --> A["Backend API"]
    A --> R["Retrieve relevant text"]
    I --> R
    R --> G["Generate a response from the retrieved text"]
    G --> A
    A --> C
```

During local development, the client and backend could be exercised together. For a server setup, the client still sends the same kind of request, while the backend and its dependencies run in a different environment. The deployment concerns are configuration, connectivity, and whether the same request behaves as expected once the backend is hosted separately.

## Walk through a fictional example

The sample below is fictional. It illustrates the behavior to check and does not report a production result.

1. **Index one document.** The fictional equipment guide says, “Borrowers may keep a portable recorder for up to three days. Return it to the equipment desk.”
2. **Ask a question.** “How long can I borrow the recorder, and where do I return it?”
3. **Check the response.** The expected answer is “Up to three days. Return it to the equipment desk.” Compare both details with the original passage.
4. **Check a question without evidence.** Ask “What is the late fee?” The passage gives no amount. A satisfactory response identifies the missing information.

This example provides two checks for a deployment walkthrough. A supported answer should preserve the details in the passage. An unsupported question should expose the gap instead of supplying a plausible figure.

The diagram and sample use generalized system concepts and fictional text. The public case study contains no internship source files or deployment materials.
