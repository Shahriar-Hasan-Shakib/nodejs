# Cloud Deployment
> Deploying to AWS, Azure, and Google Cloud

## সূচিপত্র
- [AWS Deployment](#aws-deployment)
- [Azure Deployment](#azure-deployment)
- [Google Cloud](#google-cloud)
- [Heroku](#heroku)
- [Vercel/Netlify](#vercel-netlify)

---

## AWS Deployment

### 1. AWS Elastic Beanstalk

```bash
# Install EB CLI
pip install awsebcli

# Initialize
eb init -p node.js myapp

# Create environment
eb create production

# Deploy
eb deploy

# Open app
eb open
```

```yaml
# .ebextensions/nodecommand.config
option_settings:
  aws:elasticbeanstalk:container:nodejs:
    NodeCommand: "npm start"
  aws:elasticbeanstalk:application:environment:
    NODE_ENV: production
```

### 2. AWS ECS (Fargate)

```json
// task-definition.json
{
  "family": "myapp",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "containerDefinitions": [
    {
      "name": "myapp",
      "image": "username/myapp:latest",
      "portMappings": [
        {
          "containerPort": 3000,
          "protocol": "tcp"
        }
      ],
      "environment": [
        {
          "name": "NODE_ENV",
          "value": "production"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/myapp",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```

### 3. AWS Lambda

```javascript
// handler.js
export const handler = async (event) => {
  const { httpMethod, path, body } = event;
  
  // Your application logic
  
  return {
    statusCode: 200,
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ message: 'Success' })
  };
};
```

```yaml
# serverless.yml
service: myapp

provider:
  name: aws
  runtime: nodejs20.x
  region: us-east-1

functions:
  api:
    handler: handler.handler
    events:
      - http:
          path: /{proxy+}
          method: ANY
```

---

## Azure Deployment

### Azure App Service

```bash
# Install Azure CLI
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Login
az login

# Create resource group
az group create --name myapp-rg --location eastus

# Create app service plan
az appservice plan create \
  --name myapp-plan \
  --resource-group myapp-rg \
  --sku B1 \
  --is-linux

# Create web app
az webapp create \
  --resource-group myapp-rg \
  --plan myapp-plan \
  --name myapp \
  --runtime "NODE:20-lts"

# Deploy from GitHub
az webapp deployment source config \
  --name myapp \
  --resource-group myapp-rg \
  --repo-url https://github.com/username/myapp \
  --branch main \
  --manual-integration

# Set environment variables
az webapp config appsettings set \
  --resource-group myapp-rg \
  --name myapp \
  --settings NODE_ENV=production
```

---

## Google Cloud

### Google Cloud Run

```bash
# Install gcloud CLI
curl https://sdk.cloud.google.com | bash

# Login
gcloud auth login

# Set project
gcloud config set project myproject

# Build image
gcloud builds submit --tag gcr.io/myproject/myapp

# Deploy
gcloud run deploy myapp \
  --image gcr.io/myproject/myapp \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars NODE_ENV=production
```

### Google App Engine

```yaml
# app.yaml
runtime: nodejs20

instance_class: F1

env_variables:
  NODE_ENV: 'production'

automatic_scaling:
  target_cpu_utilization: 0.65
  min_instances: 1
  max_instances: 10
```

```bash
# Deploy
gcloud app deploy
```

---

## Heroku

```bash
# Install Heroku CLI
npm install -g heroku

# Login
heroku login

# Create app
heroku create myapp

# Add Procfile
echo "web: node server.js" > Procfile

# Deploy
git push heroku main

# Set environment variables
heroku config:set NODE_ENV=production

# Scale
heroku ps:scale web=2

# View logs
heroku logs --tail

# Add PostgreSQL
heroku addons:create heroku-postgresql:hobby-dev

# Add Redis
heroku addons:create heroku-redis:hobby-dev
```

---

## Vercel/Netlify

### Vercel

```json
// vercel.json
{
  "version": 2,
  "builds": [
    {
      "src": "server.js",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "server.js"
    }
  ],
  "env": {
    "NODE_ENV": "production"
  }
}
```

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel

# Production deployment
vercel --prod
```

### Netlify (Functions)

```javascript
// netlify/functions/api.js
export async function handler(event, context) {
  return {
    statusCode: 200,
    body: JSON.stringify({ message: 'Success' })
  };
}
```

```toml
# netlify.toml
[build]
  command = "npm run build"
  functions = "netlify/functions"
  publish = "dist"

[[redirects]]
  from = "/api/*"
  to = "/.netlify/functions/:splat"
  status = 200
```

---

## Comparison

| Platform | Best For | Pricing | Scaling |
|----------|----------|---------|---------|
| AWS | Enterprise | Pay-as-you-go | Excellent |
| Azure | Microsoft ecosystem | Pay-as-you-go | Excellent |
| GCP | Data/ML workloads | Pay-as-you-go | Excellent |
| Heroku | Quick deployment | Free tier + paid | Good |
| Vercel | Serverless/Edge | Free tier + paid | Excellent |

---

**পরবর্তী**: [Production Monitoring](./60-production-monitoring.md)
