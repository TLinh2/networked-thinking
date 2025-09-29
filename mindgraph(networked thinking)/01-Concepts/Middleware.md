> Imagine you have frontend called frontend.html has function get all customers (request) and backend.cs to handle that. Do you wonder how they can communicate? And what if we need to check some information before it reachs backend logic function get all customers?

#### 1. If we want to check token before it reachs backend function

`GET /api/profile
`Authorization: Bearer <invalid_token>`
Middleware checks token → ❌ invalid → returns:
`{
  `"error": "Unauthorized"
`}`

#### 2. Where is the middle ware?
$$
\text{frontend.html} \longrightarrow \texttt{[GET] /api/customers} \longrightarrow \text{backend.cs (controller)} \longrightarrow \text{database} \\
$$
$$
\hspace{-2cm} \uparrow \\
$$
$$
\hspace{-3cm} \text{Middleware lives here}
$$


Another examples of it, Middleware could:

- Log the request method and path (`GET /api/customers`)
    
- Check if the request has a valid **auth token**
    
- Reject requests from blocked IPs
    
- Add extra **headers** to the response
    
- Modify the request/response format