# By scenarios

## Must-haves

- Problem solving platform (Public API)
- Problem-setting tools 
- Problem judge
- Basic user management (authentication)
- Templates for problem setters (needed by [@xywsxp](https://github.com/xywsxp))

## Nice-to-haves

- Advanced user management (permission, profiles, etc.)
- Forum / Wiki

# By components

## Judge

- More tunable parameters (currently only CPU and Mem)
- I/O performance improvements (`stdin`, `stdout`)
- [Low prior] Image building and image storage should be separated (should not be coupled with K8s, to prevent commit like `27ddaa4`)

## Middleware (pluggable)

### Inbound

- Routing (gateway)
- Token-based rate limit
- CAPTCHA: proof-of-work (to not rely on external platforms)
- Stateless user authentication: Issue (hard to be stateless) and validation. (+OAuth, etc.)

### Outbound

- Persistent storage
    - Directory-based (submissions and solutions)
    - Data for middleware (tokens, user ids, mappings of user profile, etc.). **Cacheable**
    - Problem metadata
    - Submission records
    - Judge

- Caching: data with clear expiration time, I/O, and latency sensitive
    - Key-value storage (e.g., Redis)

## Front-end

- Support above scenarios
- On-demand API: GraphQL 
- Maintain events, +Message queue to ensure consistency...

## UX

- Template for problem-setter (template restrictions)
