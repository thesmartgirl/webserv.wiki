Request line only, no body, detected by \n\r\n\r

Request line format: 
- GET URI HTTP_version
- example: GET /tmp/text.txt HTTP/1.1

Possible response codes:
<html><head></head><body>
Code | Meaning | When
-- | -- | --
200 | OK | Resource successfully served
301/302 | Redirect | Route configured for redirection
400 | Bad Request | Malformed HTTP request
403 | Forbidden | Resource exists but access isn't permitted
404 | Not Found | Resource doesn't exist
405 | Method Not Allowed | Route exists but GET isn't allowed
** 414 | URI Too Long | Request target exceeds your limit, if implemented
500 | Internal Server Error | Unexpected server-side failure
** 501 | Not Implemented | Method/functionality not implemented
** 505 | HTTP Version Not Supported | Unsupported HTTP version

</body></html>


should i really check headers for GET? isnt the request line enough?

what do i need to do with the query string?


                 TCP
                  │
                  ▼
             poll/accept
                  │
                  ▼
               recv()
                  │
                  ▼
         accumulate request
                  │
                  ▼
          parse HTTP request
                  │
                  ▼
             GET request?
              /        \
            NO          YES
            │            │
           405           ▼
                    route matching
                         │
                         ▼
                    path resolve
                         │
                  ┌──────┴──────┐
                  │             │
                file         directory
                  │             │
                  │       index / autoindex
                  │             │
                  └──────┬──────┘
                         ▼
                  create response
                         │
                         ▼
                    poll(POLLOUT)
                         │
                         ▼
                       send
                         │
                         ▼
                    complete?
                    /       \
                  NO         YES
                  │           │
             send more     keep/close
