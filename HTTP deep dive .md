# HTTP

* Every time a browser talks to a server, it uses **HTTP**.
* Every HTTP request is **self-contained** (i.e., no memory of past requests).
* Once the server sends the response back, it **forgets the request happened**.
* So that's why every request carries an **auth token** or **session cookie** as a form of validity of the user (to remember who is sending requests / proof), because the server doesn't remember you from time to time.

---

## The Client-Server Model

In every flow, there is a **client** and a **server**:

```mermaid
flowchart LR
    Client["Client (Browser / Webpage / App)"] -- "1. Starts connection & sends HTTP request + token/cookie" <--> Server["Server (Hosts resources)"]
    Server -- "2. Processes request & sends response (HTML, JSON, plain text)" --> Client
```

* **Client:** Usually the browser, the webpage, or an app that starts the connection and sends requests to the server through HTTP.
* **Server:** Hosts resources the user needs or whatever is stored in the server *(several techniques like sessions, cookies, and tokens are built on top of HTTP to store proof of identity, as HTTP is stateless and doesn't have memory)*. The server processes the requests and then later sends back a response via APIs or stuff like **HTML**, **JSON**, or a **plain text file**.

> **HTTP vs. HTTPS:** HTTPS and HTTP follow the same principles, but **HTTPS** is just HTTP with **TLS encryption** on top of it.

---

## QN / ANS

### 1. What is statelessness in HTTP, and what are the benefits of it?
**Ans:** Statelessness is the characteristic of the HTTP protocol in which the requests or communication between server and client is self-contained—i.e., there is no history of past request and response cycles.

**Its benefits:**
1. **Simplicity:** It's simple to use and doesn't put pressure on the server, or the server doesn't need to store user auth data itself (i.e., it's self-contained itself).
2. **Scalability:** This model is largely scalable, and several techniques like **cookies, tokens, and sessions** have been developed to scale this HTTP protocol.

---

### 2. How do we work around HTTP being stateless?
**Ans:** We work around it by building multiple techniques on top of HTTP which help us perform multiple needed tasks like **auth**, **session tracking**, etc.

---

### 3. Who always starts the connection in the client-server model?
**Ans:** The **client** always starts the connection in the client-server model.

---

## OSI Model & TCP Note

* In the **OSI model**, HTTP lives at the **7th layer**, and that's where most backend stuff happens (below layers work is for network engineers).
* Since **TCP** is connection-based, it is used instead of **UDP**.

---

## The Structure of an HTTP Message
**A Request has :**
* Method(GET,POST and so on)
* Resource URL(the **path** they are asking for)
* HTTP version (like HTTP/1.1)
* HOST(**the domain**)
* **Headers**
* A **blank file** that separates the **headers** from the body
* **Body**

