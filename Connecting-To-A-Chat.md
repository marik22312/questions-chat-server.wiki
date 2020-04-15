## Peering to  and waiting for a chat
To join the waitlist, just send the `READY_FOR_PEERING` event with the following object
```typescript
interface ReadyForPeerDto {
	userId: string;
	name: string;
}
```
If a peer is waiting on the list, you will recieve the `PEER_FOUND` with the following data
```typescript
interface ChatUser {
	socketId: string;
	userId: string;
	name: string;
}
```