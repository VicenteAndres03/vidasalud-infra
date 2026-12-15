# vidasalud-infra

Docker Compose de la mensajería de VidaSalud.

| Archivo | Qué levanta | Puertos |
|---|---|---|
| `docker-compose-rabbitmq.yml` | Cluster RabbitMQ de 2 nodos (`rabbit-1`, `rabbit-2`) | 5672/15672 y 5673/15673 |
| `docker-compose-kafka.yml` | 3 Zookeeper + 3 brokers Kafka | 9092, 9093, 9094 |
| `docker-compose-kafka-ui.yml` | Kafka-UI | 8090 |

```bash
cp .env.example .env          # en la nube: KAFKA_HOST=<IP pública de la VM>
docker compose -f docker-compose-rabbitmq.yml up -d
docker compose -f docker-compose-kafka.yml up -d
docker compose -f docker-compose-kafka-ui.yml up -d   # después de Kafka (usa su red)
docker compose -f docker-compose-kafka.yml ps
```

Verificar el cluster RabbitMQ: `docker exec rabbit-1 rabbitmqctl cluster_status` (deben aparecer los 2 nodos).

## Arquitectura Kafka

- **Zookeeper (3 nodos):** guarda los metadatos del cluster: brokers vivos, controlador elegido, tópicos y su configuración. Con 3 nodos hay quórum (mayoría) mientras 2 sigan arriba.
- **Brokers (3):** guardan los mensajes. Cada partición tiene un líder y 2 seguidores (3 réplicas, una por broker).
- **Tolerancia a fallos:** con `min.insync.replicas=2` y `acks=all` se puede apagar un broker (`docker stop kafka-2`) y el sistema sigue produciendo y consumiendo sin perder mensajes; Kafka elige un nuevo líder para las particiones afectadas.
