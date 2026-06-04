Explain the data flow from the backend to the frontend in this application.
The data flows as follows:
OrdersService (in-memory array) holds the mock data.
OrdersController exposes REST endpoints (GET /api/orders and GET /api/orders/:id).
React frontend (App.tsx) uses fetch() to call the API on mount.
Data is passed down to OrdersList.tsx, which maps over orders and garments, converting raw status strings into user-friendly labels.
This is a classic REST + fetch pattern. In a larger app, I would replace raw fetch with TanStack Query (React Query) for caching, automatic refetching, and better loading states.
2. What are the tradeoffs of using in-memory storage in OrdersService?
Pros:
Extremely simple and fast for a mini assignment.
No database setup required → quick iteration.
Cons:
Data is lost every time the server restarts.
Not thread-safe / not suitable for concurrent modifications if scaled.
No persistence, querying power, or transactions.
Production alternative: Replace with PostgreSQL + TypeORM/Prisma. Use Redis for caching frequently accessed orders.
3. How would you implement real-time updates for garment status changes across multiple staff devices?
I would add WebSockets using Socket.io or NestJS WebSocket Gateway. When a garment status is updated:
Emit an orderUpdated event.
Frontend subscribes and optimistically updates UI, then confirms with server.
This is critical in a dry-cleaning store where multiple staff members work on the same orders simultaneously.
4. What edge cases should be considered for garment status transitions?
Invalid transitions (e.g., cannot go from delivered → received).
Concurrent updates (race conditions) — should use optimistic locking or database transactions.
Partial order completion (some garments ready, others still in cleaning).
Data validation: progress tracking, billing implications, customer notifications.
Offline support / sync for mobile staff apps.
5. How would this system scale when adding features like billing, payments, and delivery tracking?
Move to proper Domain-Driven Design with separate modules (orders, payments, deliveries).
Introduce events (e.g., GarmentStatusChanged, OrderReadyForPickup).
Use CQRS pattern for complex read/write separation.
Add audit logging for every status change.
Implement role-based access (cashier vs manager vs delivery).