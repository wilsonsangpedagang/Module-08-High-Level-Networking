### Reflection

**1. Key differences between unary, server streaming, and bi-directional streaming:**
*   **Unary:** The client sends a single request and waits for a single response. It is most suitable for simple, discrete tasks like authenticating a user or fetching a single item.
*   **Server Streaming:** The client sends one request, and the server pushes a continuous stream of data back. This is ideal for real-time updates like stock prices or sending large files in chunks.
*   **Bi-directional Streaming:** Both the client and server send multiple messages independently over a continuous stream. It is best suited for real-time, two-way interactive communication, such as chat applications.

**2. Security considerations in gRPC:**
gRPC comes with built-in support for authentication, which simplifies the implementation of robust security measures in distributed systems. Additionally, data encryption is generally handled at the Presentation Layer of the OSI model, which translates and encrypts data for secure transmission before it hits the network.

**3. Challenges in bidirectional streaming (e.g., chat applications):**
A primary challenge is handling long-lived asynchronous communication sessions without freezing the application. To solve this, developers must spawn asynchronous background tasks (like `tokio::spawn`) so incoming messages do not block the main thread. Furthermore, errors must be handled gracefully (e.g., using `unwrap_or_else()`) to ensure that a single message failure does not crash the entire service.

**4. Advantages and disadvantages of `ReceiverStream`:**
The main advantage is its utility: it seamlessly converts a Tokio receiver channel into a stream format that the Tonic gRPC framework can process. This allows developers to take the receiving end of an internal channel and easily return it as a gRPC stream response. 

**5. Structuring Rust gRPC for code reuse and modularity:**
Code maintainability is achieved by placing service definitions inside a public module (e.g., `pub mod services`) and using the `tonic::include_proto!` macro. This structure automatically integrates your Protobuf definitions into Rust, generating the necessary boilerplate code and keeping the network logic modular and clean.

**6. Complex logic in `MyPaymentService`:**
In the tutorial, the `process_payment` function simply returns a hardcoded `success: true` for demonstration purposes. To handle real-world complexity, developers would need to replace this placeholder with actual business logic, such as validating the payment details, communicating with a database, or connecting to a secure external payment gateway.

**7. Impact of gRPC on distributed system architecture:**
gRPC heavily benefits distributed microservice architectures by offering a language-agnostic binary serialization format (Protobuf), which allows services written in completely different programming languages to interact seamlessly. It also abstracts complex network communication into what feels like a simple, local function call, greatly reducing development complexity.

**8. Advantages and Disadvantages of HTTP/2 vs HTTP/1.1:**
*   **Advantages:** HTTP/2 introduces multiplexing, allowing multiple concurrent requests and responses over a single connection, which eliminates the sequential bottleneck (head-of-line blocking) of HTTP/1.1. It also utilizes binary framing and header compression (HPack) to massively reduce payload sizes.
*   **Disadvantages:** A major downside of HTTP/2 and gRPC is limited web browser support. Because of this, REST (over HTTP/1.1) remains the better choice for public-facing web applications.

**9. REST request-response vs. gRPC bidirectional streaming:**
REST relies on a strict unary cycle, meaning every single request requires a fresh response. In contrast, gRPC's bidirectional streaming keeps a single TCP connection open, allowing both the client and server to push messages back and forth instantly. This makes gRPC significantly faster and more responsive for real-time needs.

**10. Schema-based (Protobuf) vs. Schema-less (JSON) payloads:**
Using Protobuf schemas ensures that every message is automatically validated against a strict API contract, and it allows for the automatic generation of client code. The resulting binary data is compact and requires very little CPU power to parse. JSON, while highly flexible, natural for web development, and human-readable, requires developers to manually add an extra validation step to ensure the data is correct.