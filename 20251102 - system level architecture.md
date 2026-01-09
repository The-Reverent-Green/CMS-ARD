# 20251102 - system level architecture

Decided architecture and reasoning
---
Microservices would be appropriate for horizontal independant scaling of the system.
Micro services are more technically complex, but allows for better availability of independant services, e.g. if the notification service is disrupted consumers should still be able to lodge a complaint.

---
Monolith would also be appropriate for PoC to investors but would need showing how to effectively adopt the scale required.
That said a modular monolith would be even better since it could use a strangler pattern to quickly and securely scale to SOA.