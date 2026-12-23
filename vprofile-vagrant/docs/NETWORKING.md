# Network communication

![Architecture](architecture.svg)

Host-only subnet: `192.168.56.0/24`; subnet mask `255.255.255.0`. NAT is used for outbound connectivity. Hostname mappings are maintained through the lab's hostmanager configuration.

| Initiator | Destination | Protocol |
|---|---|---|
| Browser | web01:80 | HTTP |
| web01 | app01:8080 | HTTP |
| app01 | db01:3306 | JDBC / MySQL protocol |
| app01 | mc01:11211 | Memcached TCP |
| app01 | rmq01:5672 | AMQP |

Each client initiates a connection from an ephemeral port. Example: `192.168.56.11:51001 → 192.168.56.12:8080`; response: `192.168.56.12:8080 → 192.168.56.11:51001`. Port 51001 is illustrative, not captured. RabbitMQ messaging is asynchronous and bidirectional.

The required traffic paths are not a complete audit of actual firewall rules. Nginx-to-Tomcat source-specific firewall access was verified in the lab.
