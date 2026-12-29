# End-to-End Request Flow: Browser to Database

### 1. Browser Request

When a user accesses a website through a browser, the browser generates an HTTP request containing the URL, request payload (body), and HTTP headers. This request needs to reach the appropriate server to be processed.

### 2. DNS Resolution Using Amazon Route 53

Computers communicate with each other using IP addresses rather than domain names. Therefore, the domain name needs to be resolved into an IP address through DNS (Domain Name System).

Amazon Route 53 provides DNS services that help resolve domain names into the corresponding IP addresses.

- **DNS Cache Hit:** If the IP address is already available in the browser's or operating system's DNS cache, it can reuse that address.
- **DNS Cache Miss:** Otherwise, the DNS resolver performs the necessary DNS lookup to obtain the IP address.

Once the IP address is resolved, the browser can establish a connection with the destination.

### 3. Content Delivery Network (CloudFront)

Before the request reaches the load balancer, it may pass through Amazon CloudFront, which is a Content Delivery Network (CDN).

CloudFront checks whether the requested content is available in its nearest edge location.

- **Cache Hit:** If the requested content is available in the edge location, CloudFront serves it directly without forwarding the request to the origin server (load balancer).
- **Cache Miss:** If the requested content is not available, CloudFront forwards the request to the origin server, where the load balancer processes it.

This reduces network latency, decreases the load on backend servers, and improves application performance.

### 4. Load Balancer

When the request reaches the load balancer, it distributes incoming traffic across multiple NGINX servers.

The load balancer checks the health of the available NGINX instances and forwards requests to healthy servers based on the configured load-balancing algorithm.

Some commonly used algorithms include:

- **Round Robin:** Distributes incoming requests sequentially across available servers.
- **Weighted Round Robin:** Distributes requests based on the assigned weight of each server, allowing more powerful servers to handle a larger share of traffic.
- **Least Connections:** Forwards requests to the server with the fewest active connections.

Health checks ensure that traffic is not forwarded to unhealthy or unavailable instances.

### 5. NGINX (Reverse Proxy)

NGINX acts as a reverse proxy between the load balancer and the backend application servers.

It provides several important functionalities:

- **Caching:** Stores frequently requested responses to reduce unnecessary backend processing.
- **Compression:** Compresses HTTP responses to reduce network bandwidth consumption.
- **SSL/TLS Termination:** Handles HTTPS connections by using SSL/TLS certificates and private keys, decrypting incoming traffic before forwarding it internally.
- **Load Balancing:** Distributes incoming requests across multiple backend servers using the `upstream` configuration block.
- **Request Routing:** Routes requests to appropriate backend services based on URL paths, headers, or other configured rules.

NGINX supports different load-balancing algorithms:

- Round Robin (default).
- Weighted Round Robin.
- Least Connections (`least_conn`).
- IP Hash.

Round Robin works well when requests have relatively similar processing times. However, if some requests take significantly longer than others, the distribution may become less efficient.

In such scenarios, Least Connections can be useful because it considers the number of active connections when selecting a backend server.

### 6. Redis (Caching Layer)

Once the request reaches the backend application server, the application checks whether the required data is available in Redis.

- **Cache Hit:** If the requested data exists in Redis, the application retrieves it directly and returns the response without querying the database.
- **Cache Miss:** If the requested data is unavailable in Redis, the application fetches it from the database, stores the result in Redis with an appropriate expiration time (TTL), and returns the response to the client.

This approach is commonly known as the **Cache-Aside Pattern (Lazy Loading)**.

It reduces database queries, improves response times, and helps the application handle a higher volume of requests.
