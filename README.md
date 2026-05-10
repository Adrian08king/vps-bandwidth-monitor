# VPS Data Usage Monitor

## Overview

This project is a centralized VPS bandwidth and usage monitoring platform that collects traffic statistics from multiple VPS providers through APIs and displays them in a unified dashboard.

The system supports:

- Multiple VPS providers
- Automatic API polling
- Usage aggregation
- Daily/monthly bandwidth tracking
- Usage alerts
- Historical statistics
- REST API backend
- Web dashboard frontend
- Docker deployment

---

# Features

## Core Features

### Provider Monitoring

Supports monitoring from:

- DigitalOcean
- Vultr
- Linode
- Hetzner
- AWS EC2
- Google Cloud
- Oracle Cloud
- Custom VPS APIs

### Usage Tracking

Tracks:

- Incoming bandwidth
- Outgoing bandwidth
- Total transfer
- Monthly usage
- Daily usage
- Current VPS status
- CPU usage
- RAM usage
- Disk usage

### Notifications

Alert system for:

- 80% monthly bandwidth reached
- 90% monthly bandwidth reached
- 100% limit exceeded
- VPS offline
- API authentication failure

### Dashboard

Dashboard includes:

- Real-time usage graphs
- Provider comparison
- VPS list
- Historical statistics
- Usage forecasting
- Traffic analytics

---

# Recommended Stack

## Backend

- Node.js + Express
- PostgreSQL
- Redis (optional caching)
- Prisma ORM
- Axios for API requests
- Node-cron for scheduled jobs

## Frontend

- Next.js
- Tailwind CSS
- Recharts
- TanStack Query

## Infrastructure

- Docker
- Docker Compose
- Nginx
- GitHub Actions

---

# Project Structure

```txt
vps-monitor/
├── backend/
│   ├── src/
│   │   ├── providers/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── jobs/
│   │   ├── db/
│   │   └── app.ts
│   ├── prisma/
│   ├── Dockerfile
│   └── package.json
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── services/
│   └── package.json
│
├── docker-compose.yml
├── .env
└── README.md
```

---

# Database Schema

## VPS Providers Table

```sql
CREATE TABLE providers (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    api_key TEXT NOT NULL,
    api_url TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);
```

## VPS Instances Table

```sql
CREATE TABLE instances (
    id SERIAL PRIMARY KEY,
    provider_id INTEGER REFERENCES providers(id),
    instance_id VARCHAR(255),
    name VARCHAR(255),
    ip_address VARCHAR(255),
    bandwidth_limit BIGINT,
    created_at TIMESTAMP DEFAULT NOW()
);
```

## Usage Logs Table

```sql
CREATE TABLE usage_logs (
    id SERIAL PRIMARY KEY,
    instance_id INTEGER REFERENCES instances(id),
    bandwidth_in BIGINT,
    bandwidth_out BIGINT,
    total_bandwidth BIGINT,
    cpu_usage FLOAT,
    ram_usage FLOAT,
    disk_usage FLOAT,
    created_at TIMESTAMP DEFAULT NOW()
);
```

---

# Backend API

## Authentication

Use JWT authentication.

### Login Endpoint

```http
POST /api/auth/login
```

### Response

```json
{
  "token": "jwt-token"
}
```

---

# Provider Integration Examples

## DigitalOcean Example

### Install Dependencies

```bash
npm install axios
```

### Provider Service

```ts
import axios from 'axios';

export async function getDigitalOceanDroplets(apiKey: string) {
  const response = await axios.get(
    'https://api.digitalocean.com/v2/droplets',
    {
      headers: {
        Authorization: `Bearer ${apiKey}`,
      },
    }
  );

  return response.data.droplets;
}
```

---

## Vultr Example

```ts
import axios from 'axios';

export async function getVultrInstances(apiKey: string) {
  const response = await axios.get(
    'https://api.vultr.com/v2/instances',
    {
      headers: {
        Authorization: `Bearer ${apiKey}`,
      },
    }
  );

  return response.data.instances;
}
```

---

## Hetzner Example

```ts
import axios from 'axios';

export async function getHetznerServers(apiKey: string) {
  const response = await axios.get(
    'https://api.hetzner.cloud/v1/servers',
    {
      headers: {
        Authorization: `Bearer ${apiKey}`,
      },
    }
  );

  return response.data.servers;
}
```

---

# Polling System

## Scheduled Monitoring Job

```ts
import cron from 'node-cron';
import { monitorAllProviders } from './services/monitor';

cron.schedule('*/15 * * * *', async () => {
  console.log('Running VPS usage monitor...');

  await monitorAllProviders();
});
```

This job runs every 15 minutes.

---

# Monitoring Service

```ts
import { getDigitalOceanDroplets } from '../providers/digitalocean';
import { prisma } from '../db/client';

export async function monitorAllProviders() {
  const providers = await prisma.provider.findMany();

  for (const provider of providers) {
    if (provider.name === 'digitalocean') {
      const droplets = await getDigitalOceanDroplets(provider.api_key);

      for (const droplet of droplets) {
        await prisma.usageLog.create({
          data: {
            instance_id: droplet.id,
            bandwidth_in: 0,
            bandwidth_out: 0,
            total_bandwidth: 0,
            cpu_usage: 0,
            ram_usage: 0,
            disk_usage: 0,
          },
        });
      }
    }
  }
}
```

---

# Frontend Dashboard

## Dashboard Features

- VPS overview cards
- Usage charts
- Provider filtering
- Monthly bandwidth statistics
- Realtime updates
- Dark mode

## Example Dashboard Layout

```txt
-------------------------------------------------
| Total VPS | Monthly Usage | Active Alerts |
-------------------------------------------------
| Usage Chart                               |
-------------------------------------------------
| VPS Table                                 |
-------------------------------------------------
```

---

# REST API Endpoints

## Providers

```http
GET    /api/providers
POST   /api/providers
DELETE /api/providers/:id
```

## VPS Instances

```http
GET /api/instances
GET /api/instances/:id
```

## Usage Logs

```http
GET /api/usage
GET /api/usage/:instanceId
```

---

# Example Express Routes

```ts
import express from 'express';
import { prisma } from '../db/client';

const router = express.Router();

router.get('/usage', async (_, res) => {
  const logs = await prisma.usageLog.findMany({
    orderBy: {
      created_at: 'desc',
    },
    take: 100,
  });

  res.json(logs);
});

export default router;
```

---

# Alert System

## Alert Rules

```ts
function checkUsage(limit: number, usage: number) {
  const percentage = (usage / limit) * 100;

  if (percentage >= 100) {
    return 'critical';
  }

  if (percentage >= 90) {
    return 'warning';
  }

  if (percentage >= 80) {
    return 'notice';
  }

  return 'ok';
}
```

---

# Docker Deployment

## docker-compose.yml

```yaml
version: '3.9'

services:
  backend:
    build: ./backend
    ports:
      - '4000:4000'
    env_file:
      - .env
    depends_on:
      - postgres

  frontend:
    build: ./frontend
    ports:
      - '3000:3000'

  postgres:
    image: postgres:15
    restart: always
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: password
      POSTGRES_DB: vpsmonitor
    ports:
      - '5432:5432'
```

---

# Environment Variables

## .env

```env
DATABASE_URL=postgresql://admin:password@localhost:5432/vpsmonitor
JWT_SECRET=supersecret
PORT=4000
```

---

# Security Recommendations

- Encrypt API keys in the database
- Use HTTPS only
- Rotate provider API keys regularly
- Use rate limiting
- Enable audit logging
- Use firewall restrictions
- Store secrets in Docker secrets or Vault

---

# Scaling Recommendations

For larger deployments:

- Use Redis queues
- Split polling workers
- Use WebSockets for realtime updates
- Add Prometheus + Grafana
- Add Kubernetes support
- Use TimescaleDB for metrics

---

# Future Improvements

## Planned Features

- Telegram alerts
- Discord alerts
- Slack integration
- AI usage forecasting
- Billing estimates
- Multi-user support
- Team access control
- Public status pages
- Mobile app

---

# Example Installation

## Clone Project

```bash
git clone https://github.com/yourname/vps-monitor.git
cd vps-monitor
```

## Install Backend

```bash
cd backend
npm install
```

## Install Frontend

```bash
cd frontend
npm install
```

## Run Development Servers

```bash
npm run dev
```

---

# Recommended API Providers

## VPS Providers with Good APIs

- DigitalOcean
- Vultr
- Hetzner
- Linode
- AWS
- Oracle Cloud
- Scaleway
- UpCloud
- OVHCloud

---

# Monitoring Architecture

```txt
+----------------+
| VPS Providers  |
+----------------+
         |
         v
+----------------+
| Polling Engine |
+----------------+
         |
         v
+----------------+
| PostgreSQL DB  |
+----------------+
         |
         v
+----------------+
| REST API       |
+----------------+
         |
         v
+----------------+
| Dashboard UI   |
+----------------+
```

---

# License

MIT License

---

# Summary

This VPS monitoring platform provides:

- Multi-provider bandwidth monitoring
- Historical usage tracking
- Realtime dashboard
- API integrations
- Alerting system
- Docker deployment
- Scalable architecture

The system is designed to be modular so new VPS providers can easily be added in the future.
