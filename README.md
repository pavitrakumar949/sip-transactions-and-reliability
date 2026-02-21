
# SIP Transactions and Reliability

### Transaction vs Dialog

A SIP transaction consists of a request and its final response.

Example:
INVITE -> 200 OK
- The ACK for a 2xx response is treated as a separate transaction.
- A SIP dialog represents a peer-to-peer relationship between two endpoints.
- A dialog is uniquely identified by: Call-ID + From tag + To tag

- Transactions are short-lived.
- Dialogs persist for the duration of the session.

##

### Provisional vs Final Responses

Provisional responses (1xx):
- Informational
- Do not complete a transaction
- Examples: 100 Trying, 180 Ringing

Final responses (2xx–6xx):
- Complete the transaction
- May indicate success or failure
- Example: 200 OK
- ACK is required only for final responses.

##

### SIP Reliability Over UDP

When SIP runs over UDP, it implements its own reliability mechanisms.

- INVITE requests are retransmitted if no response is received.
- 200 OK responses are retransmitted until an ACK is received.
- If ACK is not received, the server continues retransmitting 200 OK.
- This ensures reliable signaling.

##

### Why ACK for 2xx Is Special

- For non-2xx final responses, ACK is part of the same transaction.
- For 2xx responses to INVITE, ACK forms a separate transaction.
- This design supports proper dialog establishment and retransmission handling.
